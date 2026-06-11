# Research: sources/bpf-next/arch/powerpc/include/asm/dma.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/dma.h`
Purpose: legacy ISA DMA controller interface carried for PowerPC, mainly to satisfy shared kernel DMA APIs and some CHRP-style hardware. It defines port/register constants and inline control routines.
Key symbols/config: `MAX_DMA_CHANNELS`, `MAX_DMA_ADDRESS`, DMA controller register constants, `enable_dma/disable_dma`, `clear_dma_ff`, `set_dma_mode/page/addr/count`, `get_dma_residue`, `request_dma/free_dma`, `dma_spin_lock`.
Integration/risk/study: The header itself notes this largely does not apply to Power Macs. It is hardware-legacy and highly port/transfer-width sensitive; channel 5-7 word-address semantics are the main trap.
