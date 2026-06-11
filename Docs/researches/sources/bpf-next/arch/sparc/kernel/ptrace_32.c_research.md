# Research: sources/bpf-next/arch/sparc/kernel/ptrace_32.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/ptrace_32.c`
- Purpose: SPARC32 ptrace and ELF regset implementation.
- Important symbols: `regwindow32_get()/set()`, `genregs32_get()/set()`, `fpregs32_get()/set()`, `arch_ptrace()`, `syscall_trace()`, plus `sparc32_regsets` and legacy `ptrace32_regsets`.
- Key behavior: exposes general and FP register sets, includes the current register window contents in user-visible register dumps, and supports legacy `PTRACE_GETREGS`, `GETFPREGS`, `READTEXT`, and `WRITEDATA` flows.
- Dependencies/integration: depends on `flush_user_windows()`, `access_process_vm()`, user-regset helpers, and task `thread.kregs`.
- Risks/study notes: writable PSR bits are intentionally limited to `PSR_ICC|PSR_SYSCALL`; several FPU save/clear hooks are compiled out with `#if 0`, so correctness depends on surrounding context-switch behavior; legacy ptrace read/write converts partial copies into `-EIO`.
