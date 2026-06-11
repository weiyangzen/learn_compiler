# Research: sources/bpf-next/arch/loongarch/mm/pageattr.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/mm/pageattr.c`
- Purpose: runtime kernel page-attribute updates for exec/read-write/direct-map state changes.
- Important symbols: `__set_memory()`, `set_memory_x/nx/ro/rw()`, `kernel_page_present()`, and `set_direct_map_*_noflush()` helpers.
- Dependencies/integration: walks the kernel page tables under `init_mm` using `mm_walk`, rewrites leaf entries at any level, then flushes kernel TLBs.
- Risks: despite `_noflush` names on direct-map helpers, they still call `__set_memory()` which flushes; functions early-return for direct-mapped low addresses below `vm_map_base`, assuming those do not need page-table edits.
- Study notes: useful counterpart to generic `set_memory_*` APIs and to execmem/module text protection.
