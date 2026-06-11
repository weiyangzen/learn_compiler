# Research: sources/bpf-next/tools/testing/selftests/filesystems/fsmount_ns/Makefile

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/fsmount_ns/Makefile`
Purpose: build rule for `fsmount_ns_test`, explicitly linking shared `../utils.c`.

Important symbols/configuration: `TEST_GEN_PROGS := fsmount_ns_test`, `LDLIBS := -lcap`, custom compile rule `$(CC) $(CFLAGS) -o $@ $^ $(LDLIBS)`.

Dependencies/integration: depends on capability helpers from utils and on new mount API/syscall wrappers through included headers.

Risks/study notes: unlike many sibling makefiles, this one overrides the link rule explicitly, likely because the binary needs `utils.c` compiled in directly.
