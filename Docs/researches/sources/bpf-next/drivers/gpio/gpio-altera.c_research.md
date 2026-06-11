# Research: sources/bpf-next/drivers/gpio/gpio-altera.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-altera.c`
- Purpose: MMIO GPIO controller driver for Altera PIO IP, with optional single-parent IRQ support whose trigger type must match hardware-synthesized configuration.
- Important symbols/config: registers are simple (`DATA`, `DIR`, `IRQ_MASK`, `EDGE_CAP`); driver stores one `interrupt_trigger` from firmware property `altr,interrupt-type`, and `irq_set_type()` merely validates requested type against that fixed hardware mode; chained handlers differ for edge-capture vs level-high behavior.
- Dependencies/integration/risk/study notes: depends on platform resources and OF compatible `"altr,pio-1.0"`; locking is raw-spin based around register RMW paths; a visible quirk is function name `altera_gpio_irq_leveL_high_handler`, but behavior is still clear; this file is a good example of a GPIO IRQ domain that cannot retime triggers per-line.
