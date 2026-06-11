# Research: sources/bpf-next/arch/mips/include/asm/dma.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dma.h`
- Purpose: classic ISA/EISA 8237 DMA controller support for MIPS systems that expose PC-style DMA.
- Important symbols/config: DMA register ports, modes, limits (`MAX_DMA_ADDRESS`, `MAX_DMA_CHANNELS`), lock helpers, inline programming routines (`enable_dma`, `set_dma_addr`, `set_dma_count`, `get_dma_residue`), and request/free prototypes.
- Dependencies/integration/risk: depends on memory-mapped I/O port helpers from `asm/io.h`, spinlocks, and legacy ISA assumptions. Major risks: physical-address-only semantics, 16MB addressing limit, alignment/boundary constraints, and need to hold DMA lock around flip-flop-sensitive sequences.
