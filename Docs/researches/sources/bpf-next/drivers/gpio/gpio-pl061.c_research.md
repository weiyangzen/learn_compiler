# Research: sources/bpf-next/drivers/gpio/gpio-pl061.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-pl061.c`
AMBA PrimeCell PL061 GPIO driver with 8 lines, MMIO data-address aliasing (`base + BIT(offset + 2)`), nested IRQ support, and suspend/resume register save/restore. Important symbols are the register offsets (`GPIODIR`, `GPIOIS`, `GPIOIBE`, `GPIOIEV`, `GPIOIE`, `GPIOMIS`, `GPIOIC`), the per-device `struct pl061`, and the IRQ type logic that chooses level, single-edge, both-edge, or bad IRQ handlers. Integration is via AMBA, with a chained parent IRQ and immutable gpio irqchip; study notes are that output writes are intentionally duplicated around direction changes because the hardware forbids preloading output state, and that the driver still registers IRQ infrastructure even if no parent IRQ is present.
