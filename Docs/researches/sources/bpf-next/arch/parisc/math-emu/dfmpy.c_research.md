# Research: sources/bpf-next/arch/parisc/math-emu/dfmpy.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/math-emu/dfmpy.c`
- Purpose: double-precision multiply using a shift-add algorithm that processes four multiplier bits per iteration.
- Important symbols/deps: `dbl_fmpy`, `Dbl_leftshiftby7`, repeated `Twoword_add`, post-product normalization, `guardbit/stickybit/inexact`, and overflow/underflow/rounding helpers. Risk/study notes: manual partial-product assembly and packed guard-bit extraction make this one of the more implementation-specific arithmetic files.
