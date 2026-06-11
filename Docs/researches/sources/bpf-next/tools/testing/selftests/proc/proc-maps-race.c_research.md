# Research: sources/bpf-next/tools/testing/selftests/proc/proc-maps-race.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/proc-maps-race.c`
- Purpose: kselftest harness for `/proc/$pid/maps` tearing under concurrent VMA mutation, plus `PROCMAP_QUERY` ioctl consistency checks.
- Important symbols: fixture `proc_maps_race`; shared `vma_modifier_info`; staged state machine in `enum test_state`; mutation pairs `split_vma/merge_vma`, `shrink_vma/expand_vma`, `remap_vma/patch_vma`; `query_addr_at()` wraps `ioctl(PROCMAP_QUERY)`.
- Dependencies/integration: depends on `kselftest_harness.h`, `pthread` process-shared mutex/condvar state sync, `mmap/mremap/mprotect`, `/proc/$pid/maps`, and the procfs ioctl ABI in `linux/fs.h`.
- Risks/study notes: test logic intentionally tolerates some mixed observations but not others; boundary parsing assumes page-sized reads and newline placement are stable enough; it is strong coverage for procfs iterator consistency, not general mmap correctness.
