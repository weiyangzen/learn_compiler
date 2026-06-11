# Research: sources/bpf-next/drivers/gpio/gpio-sa1100.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-sa1100.c`
- Purpose: SA-1100 arch GPIO implementation with a singleton gpiochip, custom IRQ domain for 28 GPIO IRQs, and syscore suspend/resume handling for wake edges.
- Important symbols/config: global `sa1100_gpio_chip`, register offsets `R_GPLR`..`R_GAFR`, shadow masks `irqmask/irqrising/irqfalling/irqwake`, `sa1100_update_edge_regs()`, `sa1100_init_gpio()`.
- Dependencies/integration: machine-specific ARM code, direct access to SoC register symbols like `GPLR`, parent IRQs from `mach/irqs.h`, syscore registration rather than platform/OF probing.
- Risks: global static state and init-time registration leave little room for per-instance error handling; IRQ controller only supports edge semantics; suspend rewrites edge configuration solely from wake-enabled lines.
- Study notes: GPIO 0-10 use separate chained IRQs while 11-27 share one; `gpiochip_add_data()` is called during early init, not via devm.
