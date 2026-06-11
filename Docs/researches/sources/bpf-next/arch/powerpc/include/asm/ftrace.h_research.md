# Research: sources/bpf-next/arch/powerpc/include/asm/ftrace.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/ftrace.h`
- Purpose: PowerPC architecture glue for function tracing, dynamic ftrace, graph tracing, syscall symbol matching, and per-CPU enable/disable.
- Important symbols: `MCOUNT_ADDR`, `MCOUNT_INSN_SIZE`, `FTRACE_MCOUNT_MAX_OFFSET`, `prepare_ftrace_return()`, `struct dyn_arch_ftrace`, `arch_ftrace_get_regs()`, perf-reg fill helper, register accessors for return value/frame pointer/IP, `ftrace_graph_func()`, `this_cpu_*ftrace*()`, OOL stub structures, direct-call support via `arch_ftrace_set_direct_caller()`.
- Dependencies/integration: hooks into generic ftrace, `pt_regs`, `ftrace_regs`, PACA for PPC64 enable bits, and module trampolines.
- Risks/study notes: many behaviors are config-specific (`WITH_ARGS`, `WITH_REGS`, `OUT_OF_LINE`, `DIRECT_CALLS`). Syscall symbol matching is PowerPC-specific and intentionally aliases `sys_` with `ppc_`, `ppc32_`, `ppc64_`.
