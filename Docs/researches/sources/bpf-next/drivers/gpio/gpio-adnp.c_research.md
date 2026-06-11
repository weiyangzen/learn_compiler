# Research: sources/bpf-next/drivers/gpio/gpio-adnp.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-adnp.c`
- Purpose: I2C GPIO expander driver for Avionic Design N-bit parts, with optional nested IRQ controller support and software-emulated edge/level detection.
- Important symbols/config: register macros (`GPIO_DDR/PLR/IER/ISR/PTR`) depend on `reg_shift`, derived from `nr-gpios`; GPIO direction/value ops serialize SMBus access with `i2c_lock`; IRQ state is tracked in six per-register bitmaps (`irq_enable`, `irq_level`, `irq_rise`, `irq_fall`, `irq_high`, `irq_low`) and flushed in `adnp_irq_bus_unlock()`.
- Dependencies/integration/risk/study notes: depends on SMBus byte transactions, gpiolib irqchip helpers, and a threaded parent IRQ; `interrupt-controller` property toggles IRQ mode; `adnp_irq()` computes pending events partly from cached previous levels, but the visible code never updates `irq_level` after handling, which is a high-value point to verify when reading history or testing interrupt behavior.
