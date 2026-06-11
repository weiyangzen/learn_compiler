# Research: sources/bpf-next/arch/mips/mm/init.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/mm/init.c`
- Purpose: broad MIPS MM initialization: zero pages, coherent kmap mappings, highmem/user-page copy helpers, MAAR setup, zone limits, per-CPU setup, initmem freeing, and execmem ranges.
- Important symbols: `arch_setup_zero_pages()`, `kmap_coherent()/kunmap_coherent()`, `copy_user_highpage()`, `copy_to_user_page()`, `maar_init()`, `arch_mm_preinit()`, `setup_per_cpu_areas()`, `swapper_pg_dir`.
- Dependencies/integration: tightly coupled to TLB wiring, MMID support, folio dcache-dirty tracking, memblock, MAAR registers, fixmap layout, and page-copy codegen from `page.c`.
- Risks: coherent kmap path manually inserts/removes wired TLB entries and temporarily switches MMIDs; mistakes would be severe. MAAR setup persists configuration for secondary CPUs through a small recorded array.
- Study notes: this is the arch bring-up backbone for MM state.
