# Research: sources/bpf-next/tools/testing/selftests/tpm2/test_space.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/tpm2/test_space.sh`
Purpose: wrapper for resource-manager “space” tests, requiring `/dev/tpmrm0`. Important symbols: `ksft_skip=4` and `python3 -m unittest -v tpm2_tests.SpaceTest`. Integration role: isolates tests that depend on TPM resource manager semantics from raw TPM access tests. Study note: no version check here, only device-node presence.
