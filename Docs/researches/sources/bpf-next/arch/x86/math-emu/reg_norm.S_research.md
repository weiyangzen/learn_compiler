# Research: sources/bpf-next/arch/x86/math-emu/reg_norm.S

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/reg_norm.S`
Purpose: assembly normalization for `FPU_REG` significands, with and without underflow/overflow reporting. Important symbols: `FPU_normalize` and `FPU_normalize_nuo`; both left-shift the 64-bit significand until the top bit is set and adjust `EXP`, but only the first calls `arith_underflow/arith_overflow`. Dependencies/integration: used after arithmetic or format loads to reestablish normalized internal form and return a tag (`TAG_Valid`/`TAG_Zero`/special via helper). Risks: exponent is manipulated before rebiasing to 80x87 form, so callers must know whether `EXP` is unbiased or already rebased; underflow/overflow behavior differs materially between the two entry points.
