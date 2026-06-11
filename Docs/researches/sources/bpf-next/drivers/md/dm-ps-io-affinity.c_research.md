# Research: sources/bpf-next/drivers/md/dm-ps-io-affinity.c

Source group: `group-002081-1d590928dffd`
Grouped report: `Docs/researches/groups/group-002081-1d590928dffd_research.md`

## `sources/bpf-next/drivers/md/dm-ps-io-affinity.c`
- Purpose: multipath selector that maps CPUs to preferred paths via cpumasks, aiming for NUMA/locality-aware path choice.
- Important symbols: `struct selector.path_map[cpu]` is the direct CPU→path lookup table; `ioa_add_path()` parses a cpumask string and populates both `path_map` and `path_mask`; `ioa_select_path()` prefers the current CPU’s path, then any path on the same NUMA node, then any non-failed mapped path; `map_misses` counts CPUs with no direct mapping.
- Dependencies: DM path-selector API, cpumask allocation/parsing helpers, CPU/NUMA helpers (`get_cpu`, `cpu_to_node`, `cpumask_of_node`), and refcounting.
- Integration role: specialized selector for deployments where path performance tracks CPU locality or queue affinity rather than request depth/latency.
- Risks: failure state is a plain `bool` with no locking, so it relies on relaxed visibility being acceptable. `path_map` only allows one path per CPU; later overlaps are ignored with warnings. Selection uses `get_cpu()`/`put_cpu()`, so it temporarily disables preemption during lookup.
- Study notes: reference counting is tied to the number of CPU slots pointing at a `path_info`, not just DM path lifetime, which is why `ioa_free_path()` decrements per-CPU ownership.
