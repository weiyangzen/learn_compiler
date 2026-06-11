# Research: sources/bpf-next/drivers/irqchip/irq-loongson-htpic.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-loongson-htpic.c`
- Purpose: early-init IRQCHIP driver for Loongson HTPIC, exposing 16 cascaded PIC lines behind up to 4 parent interrupts.
- Important symbols: `struct loongson_htpic`, `htpic_irq_dispatch()`, `htpic_reg_init()`, `htpic_of_init()`, `IRQCHIP_DECLARE(..., "loongson,htpic-1.0", ...)`. `HTINT_EN_OFF` controls vector enable registers; only vector block 0 is enabled for PIC use.
- Dependencies/integration: maps MMIO with `of_iomap()`, builds child domain via `__init_i8259_irqs()`, then chains parent IRQs with `irq_set_chained_handler_and_data()`. Resume path replays register init through `syscore`.
- Risks: singleton global `htpic` means only one instance; dispatcher treats bits `>15` as spurious even though it acks a 32-bit pending register; no teardown path; resume reinitializes instead of restoring a saved mask state.
- Study notes: note the “ack all pending first” pattern in `htpic_irq_dispatch()` to prevent flood; this file is a thin bridge from HT interrupt status bits into a preexisting i8259 IRQ domain.
