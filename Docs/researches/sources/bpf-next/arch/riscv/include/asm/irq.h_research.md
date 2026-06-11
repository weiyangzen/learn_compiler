# Research: sources/bpf-next/arch/riscv/include/asm/irq.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/irq.h`
Declares arch IRQ helpers for SMP backtraces, interrupt-controller fwnode plumbing, hart index mapping, and ACPI-specific irqchip/GSI translation APIs. Integration crosses firmware description and interrupt-controller setup; the config-gated ACPI stubs make absence explicit.
