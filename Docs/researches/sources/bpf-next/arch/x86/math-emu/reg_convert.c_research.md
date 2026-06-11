# Research: sources/bpf-next/arch/x86/math-emu/reg_convert.c

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/reg_convert.c`
Purpose: converts internal register format to a form with a plain 16-bit exponent field for denormal-aware arithmetic. Important symbol: `FPU_to_exp16()`, which copies the significand, rewrites exponent with `setexponent16()`, normalizes denormals/pseudodenormals, and preserves sign in the return value. Dependencies/integration: used by compare/divide/multiply paths before calling unsigned arithmetic on denormals. Risks: the function intentionally collapses pseudodenormals into normalized values and comments that this is non-80486 behavior; it also uses type-punning through `long long *`, which is ABI/compiler-sensitive legacy code.
