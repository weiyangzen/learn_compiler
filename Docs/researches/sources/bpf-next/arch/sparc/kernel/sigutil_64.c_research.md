# Research: sources/bpf-next/arch/sparc/kernel/sigutil_64.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/sigutil_64.c`
- Purpose: saves/restores 64-bit SPARC signal-frame FPU state and register-window spill state between kernel `thread_info` storage and user `__siginfo_*` buffers.
- Important symbols: `save_fpu_state()`, `restore_fpu_state()`, `save_rwin_state()`, `restore_rwin_state()`, `FPRS_DL/FPRS_DU`, `TSTATE_PEF`, `NSWINS`, `set_thread_wsaved()`, `synchronize_user_stack()`.
- Dependencies: `current_thread_info()` layout (`fpregs`, `fpsaved`, `xfsr`, `gsr`, `reg_window`, `rwbuf_stkptrs`), low-level usercopy helpers, and SPARC FPU/window conventions.
- Integration/risk/study: strict 8-byte alignment checks gate restores; usercopy failures are accumulated via `err |= ...`; `restore_fpu_state()` clears hardware FPU enable and ORs `fpsaved[0]` with restored `fprs`, so stale state handling is worth tracing in callers.
