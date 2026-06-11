# Research: sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr_sysfs_thread_test.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr_sysfs_thread_test.c`
Purpose: verify that sysfs-written default DSCR values are visible to a thread when pinned across CPUs. Important pieces are `check_cpu_dscr_thread()`, which loops over `CPU_SETSIZE` affinity masks, and `test_thread_dscr()`, which compares both DSCR views to the expected value. Integration combines sysfs writes and runtime thread migration; risk is dependence on `sched_setaffinity()` behavior and sparse CPU IDs.
