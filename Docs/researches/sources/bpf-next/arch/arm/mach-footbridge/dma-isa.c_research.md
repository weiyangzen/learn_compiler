# Research: sources/bpf-next/arch/arm/mach-footbridge/dma-isa.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-footbridge/dma-isa.c`
- Purpose: ISA DMA controller support layered on FootBridge IO space.
- Important symbols: port table `isa_dma_port`, `isa_enable_dma()/disable_dma()`, `isa_get_dma_residue()`, `isa_dma_ops`, `isa_dma_init()` as `core_initcall`.
- Dependencies/integration/risk: mixes legacy ISA programming, Linux DMA API mapping via fallback device, and autodetection by register echo; cache-coherency expectations for old ISA drivers and channel-width handling are key study points.
