# Research: sources/bpf-next/tools/testing/selftests/cgroup/test_kmem.c

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/test_kmem.c`
- Purpose: memory-controller kernel-memory accounting tests for slab, dying memcgs, kernel stacks, percpu charges, and `/proc/kpagecgroup`.
- Important symbols: `alloc_dcache()` generates negative dentries; `test_kmem_basic()` validates slab reclaim under `memory.high`; `test_kmem_memcg_deletion()` checks aggregate accounting after many sub-cgroup deletions; `test_kmem_dead_cgroups()` polls `nr_dying_descendants`; `test_percpu_basic()` checks `memory.current` vs `memory.stat:percpu`.
- Dependencies: memory controller in v2, `pthread` for thread-heavy stack accounting, global procfs files.
- Integration role: validates kernel-memory-specific slices of memcg behavior that ordinary anon/file tests would miss.
- Risks: uses approximate accounting with a large tolerance derived from batching; some workloads are expensive (`1000` threads, many child cgroups).
- Study notes: this file is best read as “special memory buckets” coverage: slab, kernel stack, percpu, and dead-memcg cleanup.
