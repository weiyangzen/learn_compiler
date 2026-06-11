# Research: sources/bpf-next/arch/arm/mach-davinci/sram.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-davinci/sram.c`
- Purpose and role: simple SRAM allocator backed by `gen_pool`.
- Key symbols/config: `sram_get_gen_pool()`, `sram_alloc()`, `sram_free()`, `sram_init()` with `core_initcall`.
- Dependencies, risks, study notes: pool location comes from `davinci_soc_info.sram_dma/sram_len`. PM code depends on this allocator for copying suspend stubs into SRAM.
