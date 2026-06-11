# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/Makefile

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/Makefile`
Purpose: build manifest for PMU event-code validation binaries. Important config: `TEST_GEN_PROGS` enumerates constraint/validity tests, includes `../../../lib.mk` and `../../flags.mk`, forces `CFLAGS += -m64`, and links each test against shared harness/helpers (`harness.c`, `utils.c`, `event.c`, `lib.c`, `sampling_tests/misc.c`). Integration role: groups event-code tests around a shared helper stack. Risks/study notes: every binary depends on common PMU helpers, so helper ABI changes fan out broadly.
