# Research: sources/bpf-next/arch/mips/math-emu/dp_fsp.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/math-emu/dp_fsp.c`
Purpose: converts single-precision values to double precision. It maps NaN/INF/ZERO directly, normalizes denormals, and widens the mantissa without rounding because SP fits exactly in DP. Integration role is the `fcvt.d.s` helper.
