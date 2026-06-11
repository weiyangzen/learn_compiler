# Research: sources/bpf-next/tools/arch/s390/include/uapi/asm/perf_regs.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/s390/include/uapi/asm/perf_regs.h`
- Purpose: perf register numbering for s390 GPR/FPR/PSW state.
- Important symbols and deps: `enum perf_event_s390_regs` exposes `R0`..`R15`, `FP0`..`FP15`, `MASK`, `PC`.
- Integration/risk/study notes: enum order defines capture ABI; unlike some arches it includes both integer and floating-point registers in the base set.
