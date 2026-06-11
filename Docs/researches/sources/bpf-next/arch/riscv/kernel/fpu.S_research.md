# Research: sources/bpf-next/arch/riscv/kernel/fpu.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/fpu.S`
- Purpose: saves/restores full floating-point task state and provides indexed FP register get/set helpers used by misaligned emulation or debug paths.
- Important symbols: `__fstate_save`, `__fstate_restore`, `put_f32_reg/get_f32_reg`, `put_f64_reg/get_f64_reg`.
- Dependencies: task thread FPU offsets, `CSR_STATUS` `SR_FS`, FCSR access.
- Integration role: core FPU context switching and low-level register access support.
- Risks: helper jump-table logic depends on `.option norvc` to keep constant offsets; enabling compressed instructions would break indexed dispatch.
- Study notes: get/set helpers are only built under `CONFIG_RISCV_SCALAR_MISALIGNED`.
