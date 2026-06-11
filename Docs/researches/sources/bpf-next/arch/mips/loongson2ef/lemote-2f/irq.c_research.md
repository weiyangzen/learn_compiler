# Research: sources/bpf-next/arch/mips/loongson2ef/lemote-2f/irq.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/lemote-2f/irq.c`
Purpose: IRQ topology for Lemote 2F-family boards. It provides `mach_i8259_irq()` as a custom ISR-based PIC query workaround, dispatches CPU IP7/IP6/IP3/IP2 to timer/Bonito/UART/South-Bridge, and initializes polarity/edge bits plus cascade IRQ registrations. Risk: the custom PIC read path is there because generic `i8259_irq()` hangs the kernel, so this file encodes a hardware-specific workaround that must not be “simplified.”
