# Research: sources/bpf-next/arch/riscv/include/asm/irqflags.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/irqflags.h`
Implements local interrupt enable/disable/save/restore directly via `CSR_STATUS` and `SR_IE`. This is central low-level IRQ state handling; the main study point is that restore only sets `SR_IE` based on saved flags rather than rewriting all status bits.
