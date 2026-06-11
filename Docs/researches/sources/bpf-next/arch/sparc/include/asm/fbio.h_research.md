# Research: sources/bpf-next/arch/sparc/include/asm/fbio.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/fbio.h`
Purpose: SPARC framebuffer ioctl and mmap-offset definitions, plus compat 32-bit cursor/cmap structs. Important symbols: `FBIOPUTCMAP_SPARC`, CG6/TCX/CG14 offsets, `fbcmap32`, `fbcursor32`, compat ioctl numbers. Dependencies: `uapi/asm/fbio.h`. Integration role: user/kernel ABI header for framebuffer drivers on SPARC. Risks/study notes: offsets are device-family-specific and user-visible; compat structs preserve 32-bit pointer fields as `u32`.
