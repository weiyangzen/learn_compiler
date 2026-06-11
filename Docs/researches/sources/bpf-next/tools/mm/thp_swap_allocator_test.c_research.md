# Research: sources/bpf-next/tools/mm/thp_swap_allocator_test.c

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/mm/thp_swap_allocator_test.c`
Stress test for 64KB THP swap-slot allocation behavior. It allocates aligned memory for mTHP and optionally small folios, uses `MADV_HUGEPAGE`/`MADV_NOHUGEPAGE`, repeatedly performs randomized swap-in and `MADV_DONTNEED`, pages regions out with `MADV_PAGEOUT`, and reads kernel THP swap statistics from sysfs to print fallback percentages. Integration role: userspace reproducer/measurement tool for anonymous THP swapout fallback. Risks: assumes a very specific THP/swap configuration, no seeding of `rand()` makes patterns deterministic across runs, and division by zero is possible if both swapout counters do not change.
