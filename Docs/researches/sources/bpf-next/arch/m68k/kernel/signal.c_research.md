# Research: sources/bpf-next/arch/m68k/kernel/signal.c

Source group: `group-000762-c63764dfe7fb`
Grouped report: `Docs/researches/groups/group-000762-c63764dfe7fb_research.md`

## `sources/bpf-next/arch/m68k/kernel/signal.c`
- Full signal delivery/return implementation for m68k, including classic and RT frames, FPU context save/restore, exception-frame reshaping, syscall restart policy, altstack handling, and user-resume processing.
- Important symbols: `sigframe`, `rt_sigframe`, `restore_sigcontext()`, `setup_frame()`, `setup_rt_frame()`, `do_sigreturn()`, `do_rt_sigreturn()`, `do_notify_resume()`, extensive `CONFIG_MMU`/`CONFIG_FPU`/CPU-family branches.
- Integration/risk/study notes: this is ABI-critical user/kernel boundary code. Risks cluster around trap-frame format handling (`stkadj`, `formatvec`), FPU frame validation, and injected return trampolines (`sigreturn`/`rt_sigreturn`). Study the flow: capture context, place frame, patch registers, then reverse it on return.
