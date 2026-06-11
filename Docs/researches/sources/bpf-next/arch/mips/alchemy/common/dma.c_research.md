# Research: sources/bpf-next/arch/mips/alchemy/common/dma.c

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/mips/alchemy/common/dma.c`
Implements the older simple DMA channel allocator for Au1x00 parts. It exposes `request_au1000_dma`, `free_au1000_dma`, a `/proc`-style status dumper, and early init that assigns per-channel IRQ numbers by CPU type.

Key data is `au1000_dma_table[]`, `dma_dev_table[]`, and `dma_dev_table_bank2[]` for Au1100 bank 2. Integration role is legacy driver-facing DMA resource management, including IRQ request on behalf of the caller and default FIFO/mode setup. Risks: global channel state is only lightly protected, device numbering changes for Au1100 bank 2, and initialization assumes CPU-type-specific IRQ base constants are correct.
