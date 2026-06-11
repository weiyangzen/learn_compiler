# Research: sources/bpf-next/arch/arm/common/locomo.c

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/common/locomo.c`
Purpose: Core driver and bus implementation for the Sharp LoCoMo companion chip, covering child-device enumeration, IRQ fanout, GPIO helpers, DAC/frontlight controls, suspend/resume, and custom bus registration.

Important symbols/configuration: `struct locomo` stores mapped registers/IRQ state; `locomo_devices[]` enumerates child function blocks; `locomo_handler()` fans parent IRQ into four child IRQs; exported helpers include `locomo_gpio_*`, `locomo_m62332_senddata()`, `locomo_frontlight_set()`, `locomo_driver_register()`. Probe path is `__locomo_probe()/locomo_probe()` plus `locomo_setup_irq()`.

Dependencies/integration: Uses platform bus, legacy ARM IRQ APIs, `asm/hardware/locomo.h`, and a custom `locomo-bus` so subdrivers can bind by device ID rather than platform data. PM support snapshots a small set of control registers.

Risks/study notes: Extremely hardware-specific and timing-sensitive, especially the bit-banged DAC path with many `udelay()` calls and the suspend/resume register sequencing. Child-device resources are largely synthetic, so subdrivers depend on these offsets/IRQs being correct. Legacy APIs and manual `ioremap()`/`device_register()` mean lifetime and error handling deserve scrutiny.
