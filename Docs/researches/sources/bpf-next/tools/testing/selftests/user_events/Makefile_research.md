# Research: sources/bpf-next/tools/testing/selftests/user_events/Makefile

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/user_events/Makefile`
Purpose: builds four generated selftest binaries for user events. Important config: `TEST_GEN_PROGS = ftrace_test dyn_test perf_test abi_test`, `LDLIBS += -lrt -lpthread -lm`, plus `TEST_FILES := settings` and `include ../lib.mk`. Integration role: central build definition for the user_events test suite. Risks/study notes: relies on tracefs/kernel support discovered at runtime rather than via build-time gating.
