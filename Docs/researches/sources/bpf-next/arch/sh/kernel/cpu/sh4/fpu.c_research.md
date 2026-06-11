# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4/fpu.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/fpu.c`
- SH-4 FPU state management and denormal-exception emulation path. `save_fpu()`/`restore_fpu()` move both FR banks via `frchg`; `ieee_fpe_handler()` decodes the trapped instruction stream and emulates select denormal operations using helpers from `softfloat.c`.
- Integrates with trap handling through `BUILD_TRAP_HANDLER(fpu_error)` and task state via `tsk->thread.xstate->hardfpu`. Risks are big-endian caveat, hand-decoded branch-delay semantics, and partial emulation limited to a subset of FP instructions.
