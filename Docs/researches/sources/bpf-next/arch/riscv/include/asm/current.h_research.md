# Research: sources/bpf-next/arch/riscv/include/asm/current.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/current.h`
Binds `current` to register `tp` and exposes `current_stack_pointer` from `sp`. The critical assumption is that `thread_info` sits at offset 0 of `task_struct`, making this header tightly coupled to context-switch and task layout rules.
