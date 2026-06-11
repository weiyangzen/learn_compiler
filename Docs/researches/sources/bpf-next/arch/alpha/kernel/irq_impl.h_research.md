# Research: sources/bpf-next/arch/alpha/kernel/irq_impl.h

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/irq_impl.h`
Purpose: local header tying Alpha kernel IRQ implementation files together.
Important symbols: `RTC_IRQ`, declarations for ISA/SRM/PYXIS interrupt handlers, i8259 helpers, and `handle_irq`.
Dependencies/integration: consumed by multiple `irq_*.c` files and `irq_alpha.c`.
Risks/study notes: small but central; it encodes the split between platform interrupt front-ends and the shared `handle_irq` backend.
