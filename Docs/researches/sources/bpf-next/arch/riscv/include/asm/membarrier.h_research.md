# Research: sources/bpf-next/arch/riscv/include/asm/membarrier.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/membarrier.h`
Implements the arch hook for `membarrier` on `switch_mm`, issuing `smp_mb()` only when expedited membarrier states or sync-core semantics require it. The study point is the detailed scheduler/process-switch ordering argument in the comment; this is memory-model critical code.
