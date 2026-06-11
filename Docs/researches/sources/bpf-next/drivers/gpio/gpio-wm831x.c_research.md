# Research: sources/bpf-next/drivers/gpio/gpio-wm831x.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-wm831x.c`
- Purpose: Wolfson WM831x PMIC GPIO driver with IRQ mapping, pin configuration, optional debounce programming, and debugfs diagnostics.
- Important symbols/config: per-pin control register `WM831X_GPIO1_CONTROL + offset`; `wm831x_gpio_set_debounce()` repurposes GPIO function bits to encode only two supported debounce windows; `wm831x->has_gpio_ena` changes tristate semantics.
- Dependencies: WM831x MFD core APIs (`wm831x_reg_read`, `wm831x_set_bits`), IRQ domain from parent PMIC, optional platform data `gpio_base`.
- Integration role: platform child binds to the WM831x parent, clones `template_chip`, sets `ngpio` from `wm831x->num_gpio`, and registers via `devm_gpiochip_add_data()`.
- Risks/study notes: debounce is only legal when the pin is already in GPIO mode and only for narrow timing ranges; direction helpers rewrite function bits alongside direction/tristate; debug output exposes power-domain interpretation embedded in per-pin register layout.
