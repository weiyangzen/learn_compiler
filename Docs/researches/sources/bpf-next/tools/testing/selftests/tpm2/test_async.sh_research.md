# Research: sources/bpf-next/tools/testing/selftests/tpm2/test_async.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/tpm2/test_async.sh`
Purpose: wrapper that skips unless both `/dev/tpm0` and `/dev/tpmrm0` exist, then runs `AsyncTest` from `tpm2_tests`. Important symbols: `ksft_skip=4` and `python3 -m unittest -v tpm2_tests.AsyncTest`. Integration role: maps Python unittest output into kselftest execution with standard skip semantics. Risk: assumes `python3` and the local module import path are usable.
