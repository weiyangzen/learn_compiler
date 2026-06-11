# Research: sources/bpf-next/arch/sh/include/asm/dma-register.h

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/include/asm/dma-register.h`
Purpose: shared register/bitfield definitions for legacy SH DMA code and dmaengine-related code. Key symbols: register offsets `SAR/DAR/TCR/CHCR/DMAOR`, DMAOR flags, addressing/request mode bits, `CHCR_DE/TE/IE`. Integration role: hardware contract used by `dma-sh.c` and potentially other DMA code. Study note: transmit-size encoding macro inputs referenced elsewhere are expected from CPU-specific headers, while common mode bits live here.
