# Research: sources/bpf-next/arch/s390/boot/clz_ctz.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/boot/clz_ctz.c`
- Purpose: boot build wrapper for generic count-leading/trailing-zero helpers.
- Important symbols: directly includes `../../../../lib/clz_ctz.c`.
- Dependencies: implementation is elsewhere; this file only reuses it in the decompressor/boot build context.
- Integration/risk/study notes: behavior is opaque from this prompt beyond “generic helper reused in boot.”
