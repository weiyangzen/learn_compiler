# Research: sources/bpf-next/tools/testing/selftests/tpm2/tpm2.py

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/tpm2/tpm2.py`
Purpose: lightweight TPM2 protocol client and data-model layer used by the Python tests to talk directly to `/dev/tpm0` or `/dev/tpmrm0`. Important symbols: large constant tables for commands/algorithms/RC decoding, exception types like `ProtocolError`, marshaling classes `AuthCommand`, `SensitiveCreate`, `Public`, and the `Client` methods for PCR operations, policy sessions, sealing/unsealing, capability enumeration, and optional nonblocking I/O. Dependencies/integration: uses raw file I/O, `struct`, `fcntl`, `select.poll`, and unittest consumers in `tpm2_tests.py`; it is effectively the ABI surface under test. Risks/study notes: `UnknownAlgorithmIdError.__str__` and similar methods reference bare names (`alg`, `name`) instead of `self.*`, so those error paths are buggy; packet parsing is manual and assumes well-formed TPM responses.
