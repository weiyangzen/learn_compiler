# Research: sources/bpf-next/arch/loongarch/kernel/ptrace.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/ptrace.c`
Purpose: ptrace regset implementation, FPU/SIMD/LBT reg exposure, hardware breakpoint/watchpoint user ABI, and single-step support. Important symbols are `gpr_get/set`, `fpr_get/set`, `simd_get/set`, `lbt_get/set`, hw-breakpoint helpers (`ptrace_hbp_*`), `task_user_regset_view`, `arch_ptrace`, and `user_enable_single_step`. Dependencies include `save_fpu_regs`, thread flags such as `TIF_LOAD_WATCH`/`TIF_SINGLESTEP`, perf user-breakpoint APIs, and regset note types like `LOONGARCH_LSX/LASX/LBT/HW_BREAK/HW_WATCH`. Integration role: debugger-facing register and watchpoint ABI surface for both native ptrace and core dumps. Risks/study notes: SIMD regsets may pad unavailable upper lanes with `0xff`, matching lazy context state rather than zeroing; single-step is implemented through a disabled/re-enabled execute breakpoint slot, not a dedicated architectural single-step flag.
