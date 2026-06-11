# Research: sources/bpf-next/arch/mips/math-emu/dp_div.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/math-emu/dp_div.c`
Purpose: software double-precision divide. It handles special classes, raises divide-by-zero/invalid where needed, then performs restoring division over mantissas and normalizes the quotient before `ieee754dp_format()`. Study note: the quotient keeps a sticky remainder bit to preserve correct rounding.
