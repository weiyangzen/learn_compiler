# Research: sources/bpf-next/arch/sparc/kernel/signal32.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/signal32.c`
- Purpose: compat 32-bit signal delivery/return on SPARC64.
- Important symbols: `signal_frame32`, `rt_signal_frame32`, `do_sigreturn32()`, `do_rt_sigreturn32()`, `setup_frame32()`, `setup_rt_frame32()`, `do_signal32()`, `do_sys32_sigstack()`, `flush_signal_insns()`.
- Key behavior: builds/restores 32-bit signal frames, preserves v8plus upper register halves via `siginfo_extra_v8plus_t`, optionally saves FPU and register-window state, emits in-frame syscall trampolines, and restarts interrupted syscalls using SPARC carry-bit conventions.
- Dependencies/integration: depends on compat signal/user-context ABIs, `save_fpu_state()`/`restore_fpu_state()`, register-window helpers, page-table walking for instruction-cache flush, and generic signal core (`get_signal()`, `signal_setup_done()`).
- Risks/study notes: user-frame ABI is delicate and includes magic-checked v8plus extensions; `flush_signal_insns()` disables interrupts and walks current page tables directly; invalid frames or restore failures deliberately convert into `SIGSEGV`.
