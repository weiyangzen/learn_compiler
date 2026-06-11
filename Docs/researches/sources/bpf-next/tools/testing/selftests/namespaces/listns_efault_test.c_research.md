# Research: sources/bpf-next/tools/testing/selftests/namespaces/listns_efault_test.c

Source group: `group-004638-89576b7dc882`
Grouped report: `Docs/researches/groups/group-004638-89576b7dc882_research.md`

## `sources/bpf-next/tools/testing/selftests/namespaces/listns_efault_test.c`
- Purpose: stresses `listns()` fault handling when the destination buffer is invalid or becomes invalid mid-copy, while namespaces are concurrently being destroyed.
- Important symbols/config: mmap/munmap page-boundary tricks to force partial faults; `create_child()` and pidfd signaling for a tight iterator loop; mount-namespace churn via `CLONE_NEWNS`.
- Dependencies/integration: depends on `wrappers.h` for `sys_listns()`, pidfd helpers from `../pidfd/pidfd.h`, and namespace helpers from the selftests tree.
- Risks/study notes: the racing tests mostly assert “no deadlock/oops/hang” rather than specific errno in the concurrent path. Child accounting uses `waitpid(-1, ...)`, which makes early iterator exit an important behavior to keep in mind when studying failure modes.
