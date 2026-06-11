# Research: sources/bpf-next/tools/testing/selftests/rlimits/Makefile

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rlimits/Makefile`
Purpose: builds the `rlimits-per-userns` selftest.

Important symbols/configuration: `TEST_GEN_PROGS := rlimits-per-userns`; standard warning/debug `CFLAGS`.

Dependencies/integration: `include ../lib.mk` hooks it into kselftest.

Risks: none visible.

Study notes: the paired C file tests RLIMIT_NPROC interactions with user namespaces.
