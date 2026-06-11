# Research: sources/bpf-next/tools/testing/selftests/filesystems/Makefile

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/Makefile`
Purpose: top-level build manifest for a heterogeneous filesystem selftest group.

Important symbols/configuration: `TEST_GEN_PROGS := devpts_pts file_stressor anon_inode_test kernfs_test fclog`, `TEST_GEN_PROGS_EXTENDED := dnotify_test`, and `CFLAGS += $(KHDR_INCLUDES)`. Extended designation likely marks slower/special-case tests.

Dependencies/integration: includes `../lib.mk`, tying these binaries into the selftests runner. This file defines the visible test inventory for this subtree.

Risks/study notes: only build orchestration is visible here; actual runtime privilege or namespace needs are scattered across the individual test files.
