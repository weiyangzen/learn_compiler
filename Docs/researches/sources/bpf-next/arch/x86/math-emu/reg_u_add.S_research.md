# Research: sources/bpf-next/arch/x86/math-emu/reg_u_add.S

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/reg_u_add.S`
Purpose: unsigned add of two normalized same-sign `FPU_REG`s, producing a normalized rounded result. Important symbols: `FPU_u_add`, exponent alignment logic using `PARAM6/PARAM7`, shifted-out-bit accumulation into `%edx`, overflow renormalization, then tail-jump to `fpu_reg_round`. Dependencies/integration: called by higher-level signed arithmetic after sign/tag analysis; relies on `reg_round.S` for final precision and exception behavior. Risks: correctness depends on precise sticky-bit formation during right shifts; the assembly interface assumes prevalidated normalized inputs and passed exponents separately.
