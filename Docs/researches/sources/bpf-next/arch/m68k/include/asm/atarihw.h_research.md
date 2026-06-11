# Research: sources/bpf-next/arch/m68k/include/asm/atarihw.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/atarihw.h`
- Main Atari hardware description header. It provides machine-type predicates, runtime hardware-presence bits, cache maintenance helper for DMA, delay macro via MFP access, and a very wide set of MMIO structs/macros for shifter/VIDEL, DMA/FDC, YM2149, SCSI, Falcon audio, blitter, SCC, MFP, TT SCU/RTC, ACIA, DMA sound, microwire, and RTC variants.
- Integration spans almost every Atari platform subsystem. Study notes: many helpers assume fixed physical mappings and big-endian register packing; `dma_cache_maintenance()` is a good focal point because it captures platform-specific DMA/cache coherency policy in one place.
