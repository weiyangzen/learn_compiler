# Research: sources/bpf-next/drivers/pinctrl/pinctrl-pic32.c

Source group: `group-003021-14b590216d8c`
Grouped report: `Docs/researches/groups/group-003021-14b590216d8c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-pic32.c`
- Purpose: PIC32 pinctrl plus a separate GPIO/IRQ driver for PIC32MZ DA-class PPS-capable pins. The file is dominated by exhaustive PPS input/output routing tables.
- Important symbols: `struct pic32_pin_group` with per-pin `struct pic32_desc_function[]` mux mappings; `pic32_pinmux_enable()` writes PPS registers; custom pinconf params `PIN_CONFIG_MICROCHIP_DIGITAL` / `PIN_CONFIG_MICROCHIP_ANALOG`; separate probes `pic32_pinctrl_probe()` and `pic32_gpio_probe()`.
- Configuration model: `pic32_functions[]` describes logical PPS functions and admissible pin groups, while `pic32_groups[]` maps each concrete pin to the register/value needed for each function. GPIO banks are fixed 16-pin slices backed by the register constants in `pinctrl-pic32.h`.
- Dependencies/integration: relies on platform MMIO, clocks, generic pinctrl/gpiolib/irqchip, DT compatibles `microchip,pic32mzda-pinctrl` and `microchip,pic32mzda-gpio`, plus a required `microchip,gpio-bank` property for GPIO children. Both drivers register via `arch_initcall()`.
- Risks: several paths look fragile in the visible code. `pic32_gpio_set_direction()` passes a global pin number into bank-local GPIO direction helpers; `pic32_gpio_irq_set_type()` writes `irqd_to_hwirq(data)` directly instead of `BIT(hwirq)`; `pic32_gpio_get_pending()` uses `(mask && cnne_fall)` instead of bitwise `&`; `PIN_CONFIG_LEVEL` get/set semantics appear inconsistent because `get` returns direction, not output level.
- Study notes: this driver is best understood as two layers: PPS mux programming through system-wide registers, and per-bank GPIO/pinconf/IRQ control through bank-local registers. The macro-expanded tables are the real source of truth.
