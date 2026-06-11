# Research: sources/bpf-next/arch/arm64/include/asm/ftrace.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/ftrace.h`
Purpose: arm64 ftrace ABI, instruction sizing, optional argument-register capture, and function-graph hooks. Key symbols: `MCOUNT_INSN_SIZE`, `__arch_ftrace_regs`, `ftrace_regs_get_*`, `ftrace_partial_regs()`, `ARCH_TRACE_IGNORE_COMPAT_SYSCALLS`, `arch_syscall_match_sym_name()`. Depends on instruction definitions, compat detection, and dynamic ftrace configs; integrates with tracing trampolines and syscall tracing. Risks/study: compat syscalls are intentionally ignored on arm64 due to table mismatches.
