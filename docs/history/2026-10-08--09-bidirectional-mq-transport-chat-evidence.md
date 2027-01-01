# Historical evidence: bidirectional IBM MQ transport audit (8–9 October 2026)

**Source:** the operator/controller exchange associated with
[tobe4it/bergen-platform PR #42](https://github.com/tobe4it/bergen-platform/pull/42).
**Reconciled on:** 1 January 2027, against
[bergen-platform main `98ecf25a`](https://github.com/tobe4it/bergen-platform/commit/98ecf25a5f4a48d5a838b960b9f776c9b64611f6)
and [this repository's main `be7ba7ca`](https://github.com/tobe4it/bergen-mq-lab/commit/be7ba7cae28c81784735be5d7846302383fcc4b7).
**Status:** historical test evidence and design provenance, **not an
up-to-date runtime inspection, a release approval, or a request to change MQ**.

This record preserves the specific October controller outputs and design
decisions omitted from the shorter migration runbooks. It does not duplicate
their implementation instructions. Do not copy historic inventory, addresses,
service identities, key material or credentials into the repository.

## Ownership and repository disposition

The former [platform PR #42](https://github.com/tobe4it/bergen-platform/pull/42)
was **closed without merge on 17 October 2026**, following separation into
three **unmerged draft** MQ-only packages:

1. [MQ-Lab PR #1](https://github.com/tobe4it/bergen-mq-lab/pull/1):
   independent per-QMgr transport PKI, public peer CA exchange, separately
   approved preparation versus restart/activation.
2. [MQ-Lab PR #2](https://github.com/tobe4it/bergen-mq-lab/pull/2):
   ephemeral TLS 1.3 SDR/RCVR, XMITQ and bidirectional topology fixtures.
3. [MQ-Lab PR #3](https://github.com/tobe4it/bergen-mq-lab/pull/3):
   CHLAUTH/OAM, readback, failure-recovery, controller journal and negative
   checks; **stacked on PR #2**.

The new repository deliberately uses distinct RFC 5737 TEST-NET addresses
in synthetic test cases, excludes the old site-specific `host_vars` and
keeps actual LDAP/site identities in ignored local configuration. Historical
source-specific strings are **not deployable templates**.
Current acceptance is tracked in
[MQ-Lab issue #4](https://github.com/tobe4it/bergen-mq-lab/issues/4);
the separate [M13 / P2 / P14 security measure](https://github.com/tobe4it/bergen-mq-lab/issues/5)
remains open and is linked from
[platform security baseline #22](https://github.com/tobe4it/bergen-platform/issues/22).
Do not revive platform PR #42 or reopen the old platform M13 issue #35.

## Observed controller test evidence on 9 October 2026

The operator provided terminal output from `bp-controller`. The table
records **the historical source branch**; do not infer that the same tests
were executed against the subsequently sanitized MQ-Lab drafts.

| Evidence | Observed result | Boundary |
| --- | --- | --- |
| CHLAUTH planning, lifecycle, strict MQSC, command allowlist, durable journal, offline recovery and naming | `Ran 72 tests`, `OK`; Ansible `localhost ok=4 changed=0 failed=0 skipped=0` | Synthetic/offline only; no live MQSC writes |
| Transport fixtures | `Ran 9 tests`, `OK` | Fake REST/MQ/CHSTATUS; no real TLS handshake |
| Topology orchestration | `Ran 11 tests`, `OK (skipped=1)` | 10 passed; **Java compile/self-test skipped** because Java was unavailable on the controller |
| Topology acceptance gates | `Ran 7 tests`, `OK` | Synthetic Ansible acceptance outcomes only |
| Live CHLAUTH read-only audit | QMgr A `ok=5 changed=0 failed=0`; QMgr B `ok=5 changed=0 failed=0`; localhost `ok=2 changed=0 failed=0`; `verification: PASS`, `read_only: true` | Actual MQSC `DISPLAY` readbacks, but not a lock or live fixture test |
| Live certificate/CHLAUTH preflight | Each QMgr `ok=10 changed=0 failed=0` | Read-only: local transport certificate subject/issuer matched plan, sample receiver/rules absent, existing client rules and QMgr default certificate label unchanged |

The older `44`, `49` and `59` offline-test summaries preceded the
72-test suite and are **milestones, not additional independent acceptance
runs**. An early Ansible YAML parsing error was fixed in
[platform commit `b589da8`](https://github.com/tobe4it/bergen-platform/commit/b589da8);
a later truncated Python regex prevented test import until
[platform commit `48b9337`](https://github.com/tobe4it/bergen-platform/commit/48b9337cb5ca510cae2d719524cf69f5c3684691).
Only the successful reruns above count as evidence. Syntax checks alone
did not execute the test suites.

The historical operator also confirmed the separate LDAP transport-group
resolution smoke test: a temporary, narrowly scoped OAM `+inq` permission
was positively detected by its own identity, negatively checked for the
other identity and then revoked, with before/after OAM comparison. This
**did not establish permanent transport authorizations** or `+setall` /
`+put` rights. The precise historical LDAP identities are intentionally
omitted here.

## Naming contract adopted during the chat

The application code `AUDIT` replaced the temporary `BGT.<7HEX>`
fixture prefix. A seven-character uppercase hexadecimal run ID scopes
each fixture. **Existing `BGT.CLIENT` and the established negative
OAM test fixture were not renamed.**

| Purpose | Contract example, not a live object |
| --- | --- |
| Local application queue | `LQ.AUDIT.A1B2C3D.A0` |
| Local application alias | `AUDIT.A1B2C3D.A0` |
| Remote queue | `RQ.AUDIT.A1B2C3D.A.REMOTE` |
| Transmission queue | `XQ.AUDIT.A1B2C3D.AX` |
| Sender/receiver channel | `AUDIT.A1B2C3D.A2B` or `.B2A` |

Receiver/channel names must stay at most 20 characters; queues at most
48 characters. The run ID also appears in **each alias**. This reduces
collision risk, but **matching names and attributes never prove ownership**.
Before any future write, the full object namespace requires an independent
absence/baseline check; after an ambiguous write or possible replacement,
no foreign object may be deleted simply because its name matches.

The following diagram is a new schematic derived from the textual naming
decision, **not an observed deployed queue topology**:

```mermaid
flowchart LR
  R["QREMOTE: RQ.AUDIT.run.*"] --> T["Transport: TLS 1.3 SDR / RCVR"]
  T --> A["QALIAS: AUDIT.run.* on target"]
  A --> L["QLOCAL: LQ.AUDIT.run.*"]
  X["XMITQ: XQ.AUDIT.run.*"] --> T
```

## Authentication, journal and cleanup contract

For each run-scoped receiver, the proposed sequence is:
**exact default-deny `ADDRESSMAP`** → **`DEFINE RCVR` with
`SSLCAUTH(REQUIRED)`, TLS 1.3 CipherSpec and
`CERTLABL(bergentransport)`** → **specific `SSLPEERMAP`** bound to
peer subject, issuer, source IP and non-admin `MCAUSER`. Four
`MATCH(RUNCHECK)` cases cover valid identity and invalid subject,
issuer and IP. Those tests were **planned/simulated**, not executed
against live newly created receivers.

Cleanup order is reversed in a protective manner:
**remove allow** → **delete demonstrably inactive receiver** →
**remove deny last**. If rule, receiver, channel status or ownership
cannot be proven, retain the deny and report the residual for review.
No `REMOVEALL`, `FORCE`, `PURGE`, shared-object deletion or
blind cleanup retry. For A↔B messaging, additionally verify XMITQ
depth zero, no unresolved units of work, sender `INDOUBT(NO)`
and both channel directions inactive.

The simulated crash-visible journal uses an owner-only 0700 directory,
0600 files, write-ahead `INTENT`, `RESULT` and `CLEAN` records,
per-event `fsync`, chained SHA-256 integrity checks and cooperative
POSIX `flock` **only on the controller**. An unresolved intent,
`UNKNOWN` result or corrupt journal blocks another fixture run.
Checksums are not signatures; a locally recorded `CLEAN` word is
**not** independent current MQ readback or a proof of exclusive
ownership. The recovery triage explicitly refuses any automatic
cleanup, including when a later object has the same name and attributes.
Simulation passed; interrupted real MQSC execution and cross-controller
concurrency were not accepted.

## Not demonstrated / must remain open

The October preflight showed that host-side transport certificates had
expected subjects and issuers and that two **reserved sample receivers
were absent**. This does **not** show installed peer CAs in each **active**
MQ key repository. A read-only `runmqakm -cert -list` command was
suggested at the end of the chat, but **no output from it is present**.
Do not backfill a PASS. Nor was either queue-manager-to-queue-manager
TLS handshake, negotiated `SECPROT(TLSV13)`, positive/negative
`RUNCHECK` on actual created receivers, deployed LDAP/OAM routing
grants, production firewall path, actual remote PUT/GET or safe live
rollback demonstrated here.

Follow [issue #4](https://github.com/tobe4it/bergen-mq-lab/issues/4)
for independent controller inventory and backup/restore verification,
current MQ 9.4 and active TLS trust readbacks, peer-restricted network
access, runtime CHLAUTH/OAM identities, replay-resistant journaling,
negative handshake/authorization checks, and positive bidirectional
transport with residual-free cleanup. [Issue #5](https://github.com/tobe4it/bergen-mq-lab/issues/5)
continues the M13 partial/full acceptance; none of its unchecked
criteria is fulfilled solely by this historic record.

**No write authorization:** No PKI preparation, Quadlet edits/restarts,
CHLAUTH/OAM/LDAP grants, firewall writes, live channel starts, timer
activation, or deployment is approved by this document or by a
documentation-only merge.
