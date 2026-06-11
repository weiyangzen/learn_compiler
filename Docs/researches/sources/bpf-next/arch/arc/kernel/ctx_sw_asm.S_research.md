# Research: sources/bpf-next/arch/arc/kernel/ctx_sw_asm.S

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/ctx_sw_asm.S`
This is the handwritten implementation of `__switch_to`, saving previous task frame/callee state, storing `thread_info.ksp`, switching current task state, loading next task `ksp`, and restoring the next task’s kernel callee/frame state before returning. It depends on macros from `<asm/entry.h>` and offsets from generated `<asm/asm-offsets.h>`. Integration role is the core scheduler context-switch primitive. Risk is extremely high: stack layout, current-task caching, and save/restore order must exactly match `copy_thread()`, unwind assumptions, and entry/exit code.
