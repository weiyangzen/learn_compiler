# Research: sources/bpf-next/drivers/gpio/gpio-tqmx86.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-tqmx86.c`
- Purpose: TQMx86 PLD GPIO driver with 4 outputs, 4 inputs, chained IRQ support, and software-emulated both-edge interrupts.
- Important symbols/config: fixed register map, `irq_type[]` stores trigger mode plus masked/unmasked state, `tqmx86_gpio_irq_config()` rewrites per-input trigger encoding in `GPIIC`.
- Dependencies/integration: I/O-port mapped platform device, optional parent IRQ, runtime PM enabled so the IRQ subsystem can hold a PM reference on the irqdomain.
- Risks/study notes: only GPIOs 4-7 are IRQ-capable; both-edge support depends on re-reading input state and flipping the programmed edge after each interrupt.
