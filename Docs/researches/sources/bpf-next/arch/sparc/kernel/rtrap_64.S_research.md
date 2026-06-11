# Research: sources/bpf-next/arch/sparc/kernel/rtrap_64.S

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/rtrap_64.S`
- Purpose: SPARC V9 return-from-trap path covering user resumes, kernel resumes, NMI/IRQ cases, preemption, signal delivery, window restoration, and deferred FPU restore.
- Important symbols: `__handle_preemption`, `__handle_user_windows`, `__handle_signal`, `rtrap`, `rtrap_irq`, `rtrap_nmi`, `rt_continue`, `user_rtt_restore`, `kern_rtt`, plus patch sections `.sun4v_*`, `.sun_m7_*`, `.fast_win_ctrl_*`.
- Key behavior: holds interrupts off while checking `_TIF_USER_WORK_MASK`, calls `schedule`/`do_notify_resume`/`fault_in_user_windows`, restores globals and ins, switches back to user MMU context, and performs kernel/user window fill and FPU-depth unwind logic before `retry`.
- Dependencies/integration: depends on `PSTATE`, `PIL`, `TSTATE`, sun4v patching, context-tracking choice of `schedule_user`, deferred FPU save stacks in `thread_info`, and MMU ASI access.
- Risks/study notes: extremely stateful assembly with patchable instruction sequences for platform variants; manual interrupt-state transitions and window-control register use are fragile; the deferred FPU restore path assumes the `TI_FPDEPTH` stack is consistent.
