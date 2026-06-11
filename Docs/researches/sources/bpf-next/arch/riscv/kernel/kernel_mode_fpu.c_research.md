# Research: sources/bpf-next/arch/riscv/kernel/kernel_mode_fpu.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/kernel_mode_fpu.c`
- Purpose: exported helpers for temporary in-kernel FPU usage.
- Important symbols: `kernel_fpu_begin()`, `kernel_fpu_end()`.
- Dependencies: preemption control, task FPU state save/restore, `CSR_SSTATUS` `SR_FS`.
- Integration role: allows subsystems to borrow FP registers without corrupting task state.
- Risks: caller pairing is mandatory; misuse can corrupt live FPU state or leave preemption disabled.
- Study notes: implementation is simple and conservative: always save current task state, set `SR_FS`, then restore on exit.
