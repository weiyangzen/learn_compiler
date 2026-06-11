# Research: sources/bpf-next/tools/testing/selftests/perf_events/Makefile

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/perf_events/Makefile`
Purpose: build rules for several perf event selftests. Important configuration: `CFLAGS += -Wl,-no-as-needed -Wall $(KHDR_INCLUDES)`, `LDFLAGS += -lpthread`, and `TEST_GEN_PROGS := sigtrap_threads remove_on_exec watermark_signal mmap`. Dependencies/integration: includes `../lib.mk`; these tests rely on kernel perf UAPI and the kselftest harness. Risks/study notes: no per-test flags here, so runtime feature/protection differences matter more than build configuration.
