# Research: sources/bpf-next/arch/csky/abiv2/inc/abi/regdef.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/inc/abi/regdef.h`
- Purpose: ABI v2 register/calling-convention constants.
- Key symbols/config: `syscallid` is `r7`; `regs_syscallid`, `regs_fp`, `DEFAULT_PSR_VALUE`, `SYSTRACE_SAVENUM`, `TRAP0_SIZE`.
- Dependencies/integration: shared across entry, tracing, perf, syscall paths.
- Risks: defines externally visible ABI and unwinder assumptions.
- Study notes: `TRAP0_SIZE` grows from 2 to 4, matching instruction-width changes.
