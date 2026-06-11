# Research: sources/bpf-next/arch/alpha/kernel/entry.S

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/kernel/entry.S`
- Purpose: Alpha’s core trap/syscall/context-switch assembly. It defines register save/restore macros, non-syscall entry points, syscall dispatch/trace/return logic, switch-stack helpers, FPU save/restore, and fork/sigreturn trampolines.
- Dependencies/integration/risk/study notes: coupled to `asm-offsets.c`, `struct pt_regs`/`switch_stack`, PAL calls, thread flags/status, and C helpers like `syscall_trace_enter/leave`. The most important study point is the hidden restart protocol: `regs->r1/r2` shadow/preserve syscall numbers, `SYSCALL_SKIP_RETURN_RESTART_GATE` fixes injected `nr == -1` behavior and controls restartability through `$18/$26`, and any stack-layout drift here would be catastrophic.
