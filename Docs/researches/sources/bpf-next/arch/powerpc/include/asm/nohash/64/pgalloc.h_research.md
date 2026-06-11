# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/64/pgalloc.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/64/pgalloc.h`
- Purpose: 64-bit non-hash page-table allocator/populator for 4-level tables.
- Important symbols/config: `struct vmemmap_backing`, `vmemmap_list`, and alloc/free/populate helpers for `p4d`, `pud`, `pmd` using page-table slab caches.
- Dependencies/integration: used by `asm/nohash/pgalloc.h` and the generic MM layer for Book3E/non-hash 64-bit page-table construction.
- Risks/study notes: unlike 32-bit, all intermediate levels are real allocations; vmemmap backing list hints at hotplug/sparse-vmemmap coupling.
