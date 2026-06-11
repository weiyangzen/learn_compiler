# Research: sources/bpf-next/arch/mips/bmips/dma.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bmips/dma.c`
Purpose: arch-wide DMA sync hook to flush BMIPS readahead cache after DMA. Important symbols: global `bmips_rac_flush_disable`, `arch_sync_dma_for_cpu_all()`. Dependencies: boot CPU type filter, BMIPS CBR base, raw MMIO to `BMIPS_RAC_CONFIG`. Integration: plugs into MIPS DMA map ops. Risks/study notes: only handles certain BMIPS cores; quirk logic elsewhere may disable flushes to avoid crashes.
