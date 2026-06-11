# Research: sources/bpf-next/tools/testing/selftests/pid_namespace/Makefile

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/pid_namespace/Makefile`
Purpose: build rules for PID namespace regression tests. Important configuration: `CFLAGS += -g $(KHDR_INCLUDES)`, `TEST_GEN_PROGS = regression_enomem pid_max pidns_init_via_setns`, and `LOCAL_HDRS += $(selfdir)/pidfd/pidfd.h`. Dependencies/integration: includes `../lib.mk`; these tests reuse pidfd helper declarations from a sibling selftest area. Risks/study notes: cross-directory header reuse means ABI changes in `pidfd.h` affect PID namespace tests too.
