# Research: sources/bpf-next/arch/arm/kernel/asm-offsets.c

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/asm-offsets.c`
Purpose: generates assembly-visible constants from C structure/layout definitions. Important symbols/config: many `DEFINE()` calls for `task_struct`, `thread_info`, `pt_regs`, signal frames, cache, MM, MPU, kexec, SMCCC, and DMA constants. Dependencies/integration: includes kernel/arch headers and emits data consumed by `asm-offsets.h`, which in turn drives entry and low-level assembly. Risks/study: central C/asm contract file; mismatches here manifest as catastrophic low-level corruption.
