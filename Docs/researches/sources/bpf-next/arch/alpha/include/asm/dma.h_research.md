# Research: sources/bpf-next/arch/alpha/include/asm/dma.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/dma.h`
Purpose: ISA-compatible DMA controller programming for Alpha, including platform DMA address limits. Key symbols: channel/page register constants, `MAX_ISA_DMA_ADDRESS` selection, `claim_dma_lock()`, `enable_dma()`, `set_dma_addr()`, `set_dma_count()`, `get_dma_residue()`. Depends on `asm/io.h` port I/O and `alpha_mv` for generic kernels; role is low-level 8237-style DMA setup for legacy devices. Risks/study: upper-address limits vary by platform, channel 5-7 semantics are word-based, and register ordering matters (`set_dma_page()` writes hipage last to enable 32-bit mode).
