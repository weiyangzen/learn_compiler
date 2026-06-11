# Research: sources/bpf-next/arch/sparc/kernel/signal_64.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/signal_64.c`
- Purpose: native SPARC64 signal handling plus `getcontext()`/`setcontext()` support.
- Important symbols: `sparc64_set_context()`, `sparc64_get_context()`, `rt_signal_frame`, `do_rt_sigreturn()`, `setup_rt_frame()`, `do_signal()`, `do_notify_resume()`.
- Key behavior: reads/writes `ucontext` general/FPU state, only permits selected `tstate` bits to change, builds/restores rt signal frames on the biased 64-bit stack, optionally delegates to `do_signal32()` for compat tasks, and performs resume work around `user_exit()/user_enter()`.
- Dependencies/integration: depends on `uctx` layout, exception context tracking, FPU/window helpers, compat signal path, and uprobe/resume-user-mode infrastructure.
- Risks/study notes: `set_context`/`get_context` directly touch user register-window memory at `STACK_BIAS + %sp`; only rt signal frames are implemented in the visible native path; frame/address validation is minimal beyond alignment and subsequent copy faults.
