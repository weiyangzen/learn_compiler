# Research: sources/bpf-next/arch/parisc/math-emu/fcnvfxt.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/math-emu/fcnvfxt.c`
- Purpose: truncating floating-point to signed fixed-point conversions, mirroring `fcnvfx.c` but without current-rounding-mode adjustment.
- Important symbols/deps: `*_fcnvfxt` variants, shared signed fixed-point extraction macros, and inexact trap/flag emission on discarded fractional bits. Risk/study notes: this is the “round toward zero” conversion family; compare against `fcnvfx.c` to isolate exactly what rounding-mode support adds.
