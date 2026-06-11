# Research: sources/bpf-next/arch/x86/math-emu/reg_u_mul.S

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/reg_u_mul.S`
Purpose: low-level unsigned multiply of two normalized significands with ~128-bit intermediate precision. Important symbols: `FPU_u_mul`, local accumulators, exponent sum adjustment (`EXP_BIAS-1`), one-bit normalization step, and jump into `fpu_reg_round`. Dependencies/integration: used by `reg_mul.c` and denormal-converted variants; depends on shared rounding/exception exit conventions. Risks: assumes both source `sigh` values have the integer bit set; only one normalization shift is expected after multiplication, so malformed inputs would silently corrupt exponent/significand shape.
