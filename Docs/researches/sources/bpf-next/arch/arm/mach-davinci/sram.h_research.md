# Research: sources/bpf-next/arch/arm/mach-davinci/sram.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-davinci/sram.h`
- Purpose and role: public SRAM allocator interface and constants.
- Key symbols/config: `SRAM_GRANULARITY`, `sram_alloc/free`, `sram_get_gen_pool`.
- Dependencies, risks, study notes: API returns CPU virtual address plus optional DMA address; callers must know whether SRAM is DMA-capable.
