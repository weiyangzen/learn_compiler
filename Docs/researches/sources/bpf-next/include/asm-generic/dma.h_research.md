# Research: sources/bpf-next/include/asm-generic/dma.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/dma.h`
- Purpose: legacy ISA-style DMA declarations and generic defaults.
- Key symbols: `MAX_DMA_ADDRESS PAGE_OFFSET`, extern `request_dma()` / `free_dma()`.
- Dependencies/integration: kept for old drivers/subsystems expecting these symbols even on modern arches without i8237 hardware.
- Risks/study notes: mostly compatibility surface; semantics depend on `kernel/dma.c` or arch overrides.
