# Research: sources/bpf-next/arch/arm/include/asm/dma.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/dma.h`
Purpose: ARM DMA limits plus optional ISA DMA compatibility API. Important symbols are `MAX_DMA_ADDRESS`, `ARCH_LOW_ADDRESS_LIMIT`, legacy DMA mode constants, lock helpers, channel management prototypes, and address/count/mode setters. Depends on `CONFIG_ZONE_DMA` and `CONFIG_ISA_DMA_API`; integration role is both generic DMA constraint exposure and x86-style ISA DMA emulation for legacy drivers. Risks/study: the ISA API is explicitly for compatibility only, and DMA address translation uses `isa_bus_to_virt()` wrappers.
