# Research: sources/bpf-next/mm/numa_memblks.c

Source group: `group-004012-ef20525cfc25`
Grouped report: `Docs/researches/groups/group-004012-ef20525cfc25_research.md`

## `sources/bpf-next/mm/numa_memblks.c`
Purpose: owns the early NUMA memory-block model, distance table lifecycle, topology cleanup/normalization, and final registration of node ownership into memblock.

Important symbols/configuration:
- Distance-table state: `numa_distance_cnt`, `numa_distance`, `numa_reset_distance()`, `numa_set_distance()`, `__node_distance()`.
- Early topology state: `numa_nodes_parsed`, `numa_meminfo`, `numa_reserved_meminfo`.
- Memblk mutation helpers: `numa_add_memblk()`, `numa_add_reserved_memblk()`, `numa_remove_memblk_from()`, `numa_fill_memblks()`.
- Sanitization path: `numa_cleanup_meminfo()`.
- Registration path: `numa_memblks_init()` -> `numa_cleanup_meminfo()` -> `numa_emulation()` -> `numa_register_meminfo()`.
- Optional retained lookup helpers under `CONFIG_NUMA_KEEP_MEMINFO`: `phys_to_target_node()`, `memory_add_physaddr_to_nid()`.

Dependencies/integration role:
- Bridges firmware/arch NUMA parsers (`init_func`) to memblock node tagging via `memblock_set_node()`.
- Reconciles reserved/non-RAM ranges into `numa_reserved_meminfo`.
- Ensures hotplug policy correctness by clearing `MEMBLOCK_HOTPLUG` on nodes containing kernel-reserved memory in `numa_clear_kernel_node_hotplug()`.

Risks:
- `numa_cleanup_meminfo()` rejects overlapping ranges with different NIDs, but merges same-node overlaps and adjacent regions only when no foreign-node conflict exists; this logic is critical for valid topology.
- Distance-table allocation failure is sticky (`numa_distance = (void *)1LU`) until reset.
- `numa_fill_memblks()` mutates overlapping memblks in place to fill holes, which is convenient but nontrivial to reason about if later code assumes original extents.

Study notes:
- This file is the canonical source for early NUMA memblk invariants.
- Read `numa_cleanup_meminfo()` and `numa_register_meminfo()` together to understand what a “valid” NUMA meminfo means in this tree.
