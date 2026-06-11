# Research: sources/bpf-next/drivers/gpio/gpio-rockchip.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-rockchip.c`
- Purpose: Rockchip SoC GPIO bank driver tightly integrated with Rockchip pinctrl, supporting v1/v2 register layouts, bank IRQ domains, debounce, and deferred pin configuration replay.
- Important symbols/config: `gpio_regs_v1/v2`, version IDs `GPIO_TYPE_V2*`, dual-width v2 read/write helpers, `rockchip_interrupts_register()`, `rockchip_irq_set_type()`, `toggle_edge_mode` emulation for v1 both-edge IRQs.
- Dependencies/integration: depends on Rockchip pinctrl data structures from `pinctrl-rockchip.h`, parent pinctrl device lookup, DT aliases `"gpio"`, parent bank IRQ, bank clocks, optional debounce clock.
- Risks: debounce support is intentionally crippled yet still mutates hardware before returning `-ENOTSUPP`; v1 both-edge interrupts are software-emulated by flipping polarity inside the chained handler; registration falls back to `gpiochip_add_pin_range()` if DT lacks `gpio-ranges`.
- Study notes: probe matches a GPIO bank node to a pinctrl-owned `rockchip_pin_bank`; deferred output/input settings queued before GPIO probe are replayed after registration.
