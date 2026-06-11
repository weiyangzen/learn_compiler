# Research: sources/bpf-next/arch/nios2/kernel/signal.c

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/kernel/signal.c`
Purpose: realtime signal frame build/restore and syscall-restart logic. Important symbols are `struct rt_sigframe`, `rt_restore_ucontext()`, `do_rt_sigreturn()`, `rt_setup_ucontext()`, `setup_rt_frame()`, `do_signal()`, and `do_notify_resume()`; it depends on UAPI `sigcontext`, kuser sigtramp mapping, and syscall register conventions. Integration role: user signal delivery/return path; risks: gregs indexing is hand-coded and must match UAPI, and restart handling depends on `orig_r2/orig_r7` plus `regs->r1`.
