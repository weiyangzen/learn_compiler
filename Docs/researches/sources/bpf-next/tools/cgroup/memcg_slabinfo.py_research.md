# Research: sources/bpf-next/tools/cgroup/memcg_slabinfo.py

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/cgroup/memcg_slabinfo.py`
- Purpose: drgn script that reports per-memcg slab usage, including shared-slab-page accounting on newer kernels.
- Important symbols: `find_memcg_ids()`, `detect_kernel_config()`, `slub_get_slabinfo()`, `for_each_slab()`, `cache_show()`. Global `MEMCGS` maps cgroup inode IDs to `mem_cgroup` objects.
- Dependencies/integration: depends on drgn kernel introspection, slab allocator internals, per-CPU/page iteration helpers, and runtime detection of SLUB vs SLAB-ish layouts.
- Risks/study notes: only SLUB is actually supported; shared-slab accounting path is expensive because it walks all slab pages and object cgroup vectors. Very kernel-layout-sensitive, but useful for learning how memcg slab ownership is represented.
