# Research: sources/bpf-next/arch/sh/include/asm/mmzone.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/mmzone.h`
- Purpose/key symbols: NUMA and platform memory-init helpers. Provides `pfn_to_nid()`, `pfn_to_pgdat()`, `setup_bootmem_node()`, `plat_mem_setup()`, active-range addition, and `allocate_pgdat()`.
- Dependencies/integration/risks: NUMA behavior is compiled out to stubs when disabled. Risk is linear `pfn_to_nid()` scan and inclusive `<= node_end_pfn(nid)` bound semantics, which are worth checking against node range conventions elsewhere.
