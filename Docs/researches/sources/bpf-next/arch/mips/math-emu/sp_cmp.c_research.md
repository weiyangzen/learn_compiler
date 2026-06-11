# Research: sources/bpf-next/arch/mips/math-emu/sp_cmp.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/sp_cmp.c`
- Purpose: IEEE754 comparison helper with configurable unordered/less/equal/greater masks and signaling-NaN behavior.
- Important symbols: `ieee754sp_cmp()`.
- Dependencies/integration: consumes compare flags `IEEE754_CLT/CEQ/CGT/CUN`; clears exception state even for comparisons.
- Risks: compares by reinterpreting `x.bits`/`y.bits` through signed `int` temporaries and custom sign remapping, which is compact but subtle. Any assumption mismatch about `union ieee754sp.bits` signedness or endianness would be fragile.
- Study notes: NaNs short-circuit before numeric ordering.
