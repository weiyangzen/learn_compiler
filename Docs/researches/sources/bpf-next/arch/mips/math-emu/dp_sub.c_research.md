# Research: sources/bpf-next/arch/mips/math-emu/dp_sub.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/math-emu/dp_sub.c`
Purpose: software double-precision subtraction. It mirrors `dp_add.c` but flips `y`’s sign after special-case handling, aligns mantissas with sticky shifts, and normalizes the result. Study note: signed-zero behavior depends on rounding mode when cancellation yields zero.
