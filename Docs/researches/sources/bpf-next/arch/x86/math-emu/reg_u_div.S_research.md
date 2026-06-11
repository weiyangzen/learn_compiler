# Research: sources/bpf-next/arch/x86/math-emu/reg_u_div.S

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/reg_u_div.S`
Purpose: low-level unsigned division for normalized significands, with fast path for 32-bit divisors and full multiword path otherwise. Important symbols: `FPU_u_div`, local accumulators/results, `FPU_ovfl_flag`, preparation of rounding indicator in `%eax` before jumping to `fpu_reg_round`. Dependencies/integration: called only after higher-level tag/sign logic in `reg_divide.c`; uses shared rounding exit and expects divisor normalized. Risks: this is hand-rolled long division with many corrective subtract paths and PARANOID-only sanity checks; rounding information is approximate-by-design and encoded into specific `%eax` sentinel ranges, which is easy to break if modified.
