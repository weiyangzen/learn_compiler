# Research: sources/bpf-next/arch/sparc/kernel/signal_32.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/signal_32.c`
- Purpose: native SPARC32 signal delivery, return, resume notification, and old `sigstack` syscall support.
- Important symbols: `signal_frame`, `rt_signal_frame`, `do_sigreturn()`, `do_rt_sigreturn()`, `setup_frame()`, `setup_rt_frame()`, `do_signal()`, `do_notify_resume()`, `do_sys_sigstack()`.
- Key behavior: saves current register/FPU/window state into signal frames, places a userspace trap trampoline if no restorer is supplied, restarts interrupted syscalls by stashing `orig_i0` in `%g6`, and processes `_TIF_SIGPENDING`/`_TIF_NOTIFY_*` on resume.
- Dependencies/integration: depends on `flush_sig_insns()`, `used_math()`, thread window buffers, signal core helpers, and resume-user-mode work.
- Risks/study notes: supports both legacy and rt signal frame ABIs; restart logic is constrained by glibc assumptions about preserved globals; invalid setup sometimes escalates to `SIGILL`-exit rather than simple failure.
