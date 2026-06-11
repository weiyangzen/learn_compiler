# Research: sources/bpf-next/tools/testing/selftests/kselftest_harness/Makefile

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kselftest_harness/Makefile`
- Purpose: build/run metadata for harness selftests.
- Important configuration: `TEST_GEN_PROGS_EXTENDED := harness-selftest`, `TEST_PROGS := harness-selftest.sh`, `TEST_FILES := harness-selftest.expected`, `EXTRA_CLEAN := harness-selftest.seen`.
- Dependencies/integration: includes `../lib.mk`, so actual build/install/test orchestration is delegated to the shared selftests make infrastructure.
- Study notes: this file declares one compiled binary plus one shell-based verifier; the `.expected` golden output is treated as a test asset, not a generated file.
