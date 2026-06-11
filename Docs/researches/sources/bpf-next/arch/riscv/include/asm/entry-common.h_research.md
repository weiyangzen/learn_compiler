# Research: sources/bpf-next/arch/riscv/include/asm/entry-common.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/entry-common.h`
Defines a user-exit preparation hook that restores deferred vector state, plus declarations for page fault, breakpoint, misaligned access, and user CFI handlers. Integration is exception return flow; the notable risk is the special-case vector restore with IRQs already disabled and no separate vstate flag bookkeeping.
