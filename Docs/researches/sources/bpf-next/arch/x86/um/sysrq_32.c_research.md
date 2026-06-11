# Research: sources/bpf-next/arch/x86/um/sysrq_32.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/sysrq_32.c`
Purpose: prints 32-bit UML register state for sysrq/debugging. Important symbol: `show_regs()`. Dependencies: ptrace register accessors, taint info, SMP CPU id. Integration role: diagnostic dump path. Risks/study notes: formatting is old-style and selective.
