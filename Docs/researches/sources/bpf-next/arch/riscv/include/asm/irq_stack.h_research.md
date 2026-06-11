# Research: sources/bpf-next/arch/riscv/include/asm/irq_stack.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/irq_stack.h`
Defines per-CPU IRQ stack pointers, `call_on_irq_stack()`, and VMAP-stack allocation alignment rules. The main integration concern is keeping VMAP stack alignment consistent so overflow detection works.
