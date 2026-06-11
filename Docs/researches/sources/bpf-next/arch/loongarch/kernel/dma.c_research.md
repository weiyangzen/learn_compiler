# Research: sources/bpf-next/arch/loongarch/kernel/dma.c

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/kernel/dma.c`
- Purpose/keys: `acpi_arch_dma_setup()` reads ACPI DMA ranges, derives maximum reachable DMA address, and clamps device DMA masks/limits accordingly.
- Deps/role: hooks LoongArch devices into generic ACPI DMA-direct policy.
- Risks/notes: only updates masks when ACPI supplies a range map; otherwise devices keep existing defaults.
