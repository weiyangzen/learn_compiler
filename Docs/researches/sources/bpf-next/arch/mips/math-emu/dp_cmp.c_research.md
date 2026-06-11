# Research: sources/bpf-next/arch/mips/math-emu/dp_cmp.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/math-emu/dp_cmp.c`
Purpose: double-precision compare helper used by branch/compare emulation. It handles NaN signaling rules via `sig`, normalizes ordering by sign-bit transforms on raw `bits`, and tests requested comparison masks (`IEEE754_CLT/CEQ/CGT/CUN`). Risk: compare semantics are ABI-visible because they drive condition-code results and exceptions.
