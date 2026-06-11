# Research: sources/bpf-next/arch/powerpc/math-emu/fnmsub.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/fnmsub.c`
Negative multiply-subtract: computes `A*C + (-B)` and then negates the non-NaN result sign. Combines the sign handling patterns from `fmsub` and `fnmadd`. Risk is mostly semantic subtlety around NaNs and exact fused behavior.
