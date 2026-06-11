# Research: sources/bpf-next/arch/riscv/include/asm/mmu_context.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/mmu_context.h`
Declares `switch_mm()` and inline helpers for `activate_mm`, `init_new_context`, optional pointer untag mask, and `deactivate_mm`. Integration is scheduler/MM core; the main risks are ASID allocator/static-key behavior and correct resetting/locking of `pmlen` state for pointer masking.
