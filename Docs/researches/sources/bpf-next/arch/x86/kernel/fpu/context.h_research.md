# Research: sources/bpf-next/arch/x86/kernel/fpu/context.h

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/fpu/context.h`
Defines inline helpers for FPU register-state ownership tracking. Important symbols are `__cpu_invalidate_fpregs_state()`, `__fpu_invalidate_fpregs_state()`, `fpregs_state_valid()`, `fpregs_activate()/deactivate()`, and `fpregs_restore_userregs()`. Dependencies are per-CPU `fpu_fpregs_owner_ctx`, `struct fpu::last_cpu`, task-flag `TIF_NEED_FPU_LOAD`, tracepoints, and `restore_fpregs_from_fpstate()`. Integration role is maintaining the lazy/eager correctness contract between hardware FPU registers and in-memory task fpstate; risks are subtle stale-owner bugs if any caller mutates registers or memory without invalidating the right side. Study note: ownership is a conjunction of CPU-local owner pointer and `last_cpu`, not either field alone.
