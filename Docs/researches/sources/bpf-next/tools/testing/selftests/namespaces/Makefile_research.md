# Research: sources/bpf-next/tools/testing/selftests/namespaces/Makefile

Source group: `group-004638-89576b7dc882`
Grouped report: `Docs/researches/groups/group-004638-89576b7dc882_research.md`

## `sources/bpf-next/tools/testing/selftests/namespaces/Makefile`
- Purpose: build manifest for namespace selftests in this directory.
- Important symbols/config: `CFLAGS += -Wall -O0 -g $(KHDR_INCLUDES) $(TOOLS_INCLUDES)`, `LDLIBS += -lcap`, and `TEST_GEN_PROGS := ...` enumerating all test binaries.
- Dependencies/integration: includes `../lib.mk`; several targets declare an extra dependency on `../filesystems/utils.c`, matching test files that use helper routines from that subtree.
- Risks/study notes: build depends on libcap and the shared selftests infrastructure; the explicit per-target `utils.c` dependency list is manual, so new helper users can be missed if the list is not updated.
