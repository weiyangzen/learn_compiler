# Research: sources/bpf-next/arch/arc/kernel/entry.S

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/entry.S`
This shared assembly file provides syscall wrappers (`sys_clone_wrapper`, `sys_clone3_wrapper`), `ret_from_fork`, non-TLB exception handlers, trap/syscall dispatch, syscall tracing hooks, signal/resume work checks, and the Linux-specific pre-return slow paths. It integrates assembly trap entry with C helpers such as `syscall_trace_enter/exit`, `do_signal`, `do_notify_resume`, `schedule`, and `preempt_schedule_irq`. This is the main boundary where low-level saved state becomes Linux task/signal/scheduler semantics. Risk: it mixes user-return policy, tracing, signal delivery, and restart semantics, so small changes can regress ptrace, restartable syscalls, or preemption.
