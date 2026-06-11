# Research: sources/bpf-next/lib/cpumask.c

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/cpumask.c`
- Purpose: out-of-line `cpumask` helpers for allocation and CPU selection/distribution. It provides the non-inline pieces needed when `CONFIG_CPUMASK_OFFSTACK` is enabled and exports the common selection helpers.
- Key symbols: `alloc_cpumask_var_node()`, `alloc_bootmem_cpumask_var()`, `free_cpumask_var()`, `free_bootmem_cpumask_var()`, `cpumask_local_spread()`, `cpumask_any_and_distribute()`, `cpumask_any_distribute()`, per-CPU `distribute_cpu_mask_prev`. Dependencies include slab/memblock allocators, NUMA helpers, `cpu_online_mask`, and per-CPU accessors.
- Risks/study notes: `cpumask_local_spread()` wraps by `num_online_cpus()`, so callers always get some online CPU but pay topology-search cost. Distribution helpers intentionally skip CPU 0 on first use because `distribute_cpu_mask_prev` starts at 0 and selection uses “next-and-wrap”.
