# Research: sources/bpf-next/arch/x86/include/asm/dma.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/dma.h`
- Purpose: ISA DMA controller definitions and inline programming helpers for 8237-compatible DMA.
- Important symbols: controller/register constants, DMA mode values, `claim_dma_lock()/release_dma_lock()`, `enable_dma()`, `disable_dma()`, `clear_dma_ff()`, `set_dma_mode()`, `set_dma_page()`, `set_dma_addr()`, `set_dma_count()`, `get_dma_residue()`, request/free prototypes.
- Dependencies/integration: uses port I/O helpers and optional ISA DMA lock; relevant for legacy drivers and low-memory DMA constraints.
- Risks/study notes: comments are essential: channel width differences, boundary limits, low-16MB restriction, and page/count encoding rules are hardware-critical.
