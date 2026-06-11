# Research: sources/bpf-next/arch/arm/kernel/irq.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/irq.c`
- Purpose: core ARM IRQ setup and top-level IRQ dispatch glue.
- Important symbols/config: optional IRQ stacks via `CONFIG_IRQSTACKS`; dispatcher `handle_IRQ()`; arch init `init_IRQ()`; `arch_show_interrupts()`; sparse IRQ probe hook `arch_probe_nr_irqs()`.
- Dependencies: machine descriptor callbacks, OF irqchip init, L2 cache init paths, softirq stack helpers.
- Integration role: initializes interrupt controller path, optional per-CPU IRQ stacks, L2 cache controller wiring, and provides `/proc/interrupts` arch-specific lines.
- Risks: falls back between DT and machine-desc paths; invalid IRQ numbers are tolerated and acknowledged via `ack_bad_irq()`.
- Study notes: `handle_IRQ()` only handles already-decoded IRQ numbers; first-level demuxers are expected to call it after their own decode.
