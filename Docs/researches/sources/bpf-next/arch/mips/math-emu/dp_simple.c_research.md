# Research: sources/bpf-next/arch/mips/math-emu/dp_simple.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/math-emu/dp_simple.c`
Purpose: implements `neg` and `abs` for doubles. In 2008 mode it flips/clears the sign bit directly; otherwise it falls back to subtraction/addition under temporary rounding-mode changes. Risk: behavior intentionally differs based on `ieee754_csr.abs2008`.
