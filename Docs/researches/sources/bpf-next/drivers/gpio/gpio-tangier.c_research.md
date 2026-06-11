# Research: sources/bpf-next/drivers/gpio/gpio-tangier.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-tangier.c`
- Purpose: reusable Intel Tangier GPIO core providing MMIO GPIO, IRQ, debounce, pin-range, and suspend/resume support.
- Important symbols/config: register helpers `gpio_reg*()`, `struct tng_gpio_context`, `tng_irqchip`, exported `devm_tng_gpio_probe()`, debounce via `GFBR`, level/edge selection via `GITR` and `GLPR`.
- Dependencies/integration: expects a pre-filled `struct tng_gpio` from platform-specific code, integrates with gpiolib IRQ domains, pinctrl generic config, and PM via exported `tng_gpio_pm_ops`.
- Risks/study notes: output value and direction are written in separate steps, so direction switching is not one locked transaction; resume restores saved levels through `GPSR`, which is worth checking carefully for low-output restoration semantics.
