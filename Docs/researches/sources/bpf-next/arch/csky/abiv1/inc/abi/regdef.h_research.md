# Research: sources/bpf-next/arch/csky/abiv1/inc/abi/regdef.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv1/inc/abi/regdef.h`
- Purpose: ABI v1 register naming/constants for syscall and trap conventions.
- Key symbols/config: `syscallid` is `r1`; `regs_syscallid`, `regs_fp`, `DEFAULT_PSR_VALUE`, `SYSTRACE_SAVENUM`, `TRAP0_SIZE`.
- Dependencies/integration: included by entry/ptrace/perf/ftrace-related code.
- Risks: these constants define debugger, tracing, and syscall ABI expectations.
- Study notes: especially useful when comparing v1 versus v2 saved-register layouts.
