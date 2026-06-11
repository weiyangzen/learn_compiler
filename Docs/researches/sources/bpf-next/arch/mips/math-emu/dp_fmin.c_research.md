# Research: sources/bpf-next/arch/mips/math-emu/dp_fmin.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/math-emu/dp_fmin.c`
Purpose: implements IEEE-754-2008 `MIN.D` and `MINA.D`. Structure mirrors `dp_fmax.c` but selects minimum or minimum-magnitude results, preserving signed-zero semantics. Study note: paired reading with `dp_fmax.c` helps verify the intended tie/sign rules.
