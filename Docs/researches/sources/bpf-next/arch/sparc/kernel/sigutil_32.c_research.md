# Research: sources/bpf-next/arch/sparc/kernel/sigutil_32.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/sigutil_32.c`
- Purpose: SPARC32 implementations of signal helper routines for FPU and register-window state preservation.
- Important symbols: `save_fpu_state()`, `restore_fpu_state()`, `save_rwin_state()`, `restore_rwin_state()`.
- Key behavior: forces an FPU save if needed, copies FP register/queue state into signal buffers, restores saved window buffers into `thread_info`, then calls `synchronize_user_stack()` to push them back to user memory.
- Dependencies/integration: depends on `fpsave`, `PSR_EF`, `TIF_USEDFPU` or `last_task_used_math`, `thread_info` window buffers, and the signal frame helper types.
- Risks/study notes: alignment and `access_ok()` checks are strict; `restore_rwin_state()` accepts up to `NSWINS` buffered windows then fails if stack synchronization leaves residual windows; correctness differs between SMP and non-SMP FPU ownership models.
