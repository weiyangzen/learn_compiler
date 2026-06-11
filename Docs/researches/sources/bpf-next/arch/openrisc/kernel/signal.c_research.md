# Research: sources/bpf-next/arch/openrisc/kernel/signal.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/signal.c`
- Purpose: signal frame construction/restoration, `rt_sigreturn`, and return-to-user pending-work handling.
- Important symbols: `struct rt_sigframe`, `restore_sigcontext`, `setup_rt_frame`, `do_signal`, `do_work_pending`.
- Dependencies/integration: depends on UAPI `sigcontext/ucontext`, `pt_regs` ABI, FPU save/restore, syscall restart conventions, and `entry.S` work-pending path.
- Risks/study notes: signal trampoline bytes are hand-encoded instructions in user stack; `restore_sigcontext()` copies raw GPR block directly and then masks off supervisor bit. Restart logic must stay aligned with syscall entry path.
