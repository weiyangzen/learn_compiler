# Research: sources/bpf-next/arch/m68k/include/asm/mac_via.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/mac_via.h`
Purpose: comprehensive bit/register definitions for Macintosh VIA/RBV hardware and their IRQ/power/ADB/floppy/video roles. Important symbols are the many `VIA1A_*`, `VIA1B_*`, `VIA2A_*`, `VIA2B_*` bit masks, register offsets `vBuf*`/`vIFR`/`rIFR`/`rIER`, monitor-type values, globals `via1`, `via2`, `rbv_present`, and IRQ helpers like `via_register_interrupts()`. Integration role is foundational Macintosh interrupt and miscellaneous hardware control glue. Risks/study notes: comments document model-specific repurposing of bits, so any generic handling across Mac models is inherently tricky.
