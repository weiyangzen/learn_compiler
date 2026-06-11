# Research: sources/bpf-next/tools/testing/selftests/tpm2/Makefile

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/tpm2/Makefile`
Purpose: registers TPM2 shell wrappers and extended Python tests with kselftest. Important configuration: `TEST_PROGS := test_smoke.sh test_space.sh test_async.sh` and `TEST_PROGS_EXTENDED := tpm2.py tpm2_tests.py`. Integration role: separates runnable wrappers from Python modules that the wrappers import. Study note: actual test selection and skip logic live in the shell and Python code.
