# Research: sources/bpf-next/tools/testing/selftests/tpm2/tpm2_tests.py

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/tpm2/tpm2_tests.py`
Purpose: unittest suite covering basic seal/unseal, policy PCR behavior, error propagation, resource-manager spaces, and nonblocking TPM access. Important symbols: `SmokeTest`, `SpaceTest`, `AsyncTest`, helper `determine_bank_alg()`, and explicit RC assertions such as `TPM2_RC_AUTH_FAIL`, `TPM2_RC_POLICY_FAIL`, and layered `TPM2_RC_COMMAND_CODE | TSS2_RESMGR_TPM_RC_LAYER`. Dependencies/integration: imports `tpm2.Client`, uses direct access to `client.tpm` for partial-read/write edge cases, and is invoked by the shell wrappers. Risks/study notes: tests mutate PCRs and lockout-related state, rely on real TPM behavior, and contain broad `except:` blocks that can hide unexpected failure modes before final assertions.
