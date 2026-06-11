# Research: sources/bpf-next/arch/alpha/kernel/signal.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/signal.c`
- Alpha signal delivery/return implementation, including OSF/1 compatibility syscalls and Linux `rt_sigaction`, plus user-frame construction and syscall-restart handling.
- Important symbols: `osf_sigprocmask`, `osf_sigaction`, `rt_sigaction`, `do_sigreturn`, `do_rt_sigreturn`, `setup_frame`, `setup_rt_frame`, `restore_sigcontext`, `do_work_pending`; ABI structs `sigframe` and `rt_sigframe`; hardcoded trampoline instructions `INSN_*`.
- Dependencies/integration: tightly coupled to Alpha register layout (`pt_regs`, `switch_stack`, `wrusp/rdusp`), ptrace breakpoint helpers, `signal_setup_done`, saved FPU state in `current_thread_info()->fp`, and syscall exit path through `ret_from_sys_call`.
- Risks/study notes: frame layout is ABI-sensitive (`compile_time_assert` on `rt_sigframe` offset); non-RT path assumes `_NSIG_WORDS == 1`; user trampolines are emitted onto the signal stack when no restorer is supplied; restore failures deliberately convert to `SIGSEGV`.
