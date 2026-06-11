# Research: sources/bpf-next/drivers/i2c/busses/i2c-uniphier-f.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-uniphier-f.c`
- Purpose: FIFO-capable Socionext UniPhier I2C master driver using interrupts, explicit FIFO management, and bus recovery support.
- Important symbols/config: large register map (`UNIPHIER_FI2C_*`), interrupt groups (`UNIPHIER_FI2C_INT_FAULTS`, `UNIPHIER_FI2C_INT_STOP`), transfer flags (`RD`, `STOP`, `MANUAL_NACK`, `BYTE_WISE`, `DEFER_STOP_COMP`), and `UNIPHIER_FI2C_FIFO_SIZE = 8`.
- Dependencies: platform device/MMIO/IRQ/clock subsystems, OF `clock-frequency`, I2C core/recovery helpers, and `readl_poll_timeout()` for deferred STOP completion.
- Integration role: `probe()` maps registers, enables clock, derives timing from `clk_rate / bus_speed`, initializes hardware, requests IRQ, and registers the adapter; PM suspend/resume toggles the clock and reinitializes HW.
- Risks: read-path complexity is high because of a documented hardware bug on read NAK after address phase; correctness depends on careful `enabled_irqs` and `flags` updates under spinlock.
- Study notes: TX and RX are split into `*_init()` helpers, IRQ handler drives FIFO refill/drain and completion, and recovery uses controller reset plus generic SCL recovery via bus monitor pins.
