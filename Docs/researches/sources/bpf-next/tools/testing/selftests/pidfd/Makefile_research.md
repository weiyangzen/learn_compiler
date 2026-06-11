# Research: sources/bpf-next/tools/testing/selftests/pidfd/Makefile

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/pidfd/Makefile`
Purpose: build rules for the pidfd selftest suite and one extended exec helper binary. Important configuration: `CFLAGS += -g $(KHDR_INCLUDES) $(TOOLS_INCLUDES) -pthread -Wall`, a large `TEST_GEN_PROGS` list, and `TEST_GEN_PROGS_EXTENDED := pidfd_exec_helper`. Dependencies/integration: includes `../lib.mk`; many tests rely on threads, clone3 helpers, and recent pidfd ioctls. Risks/study notes: this directory is tracking evolving pidfd/pidfs ABI, so helper binaries and header fallbacks are part of the test surface.
