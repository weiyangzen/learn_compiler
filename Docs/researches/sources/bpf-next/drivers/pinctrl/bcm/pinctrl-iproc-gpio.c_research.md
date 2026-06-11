# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-iproc-gpio.c

Source group: `group-002995-0b77e0345839`
Grouped report: `Docs/researches/groups/group-002995-0b77e0345839_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-iproc-gpio.c`
- **Purpose:** iProc GPIO driver with integrated gpiochip, irqchip, and a local pinctrl/pinconf device for GPIO-only pad settings.
- **Important symbols/config:** Register sets for data, direction, interrupts, pull resistors, and drive strength; `struct iproc_gpio`; optional external `io_ctrl` block with `IOCTRL_TYPE_AON` or `IOCTRL_TYPE_CDRU`; pinconf disable mask logic for SoC variants.
- **Dependencies/integration:** Uses gpiolib, irqchip helpers, generic pinconf bindings, and optionally external pinmux through `pinctrl_gpio_request/free` when `gpio-ranges` is present in DT. Compatible strings select feature subsets such as no pinconf or no drive-strength support.
- **Behavior notes:** Interrupts are banked in 32-pin chunks and handled through a chained parent IRQ. A small local pinctrl device exposes one logical group (`gpio_grp`) and supports `PIN_CONFIG_BIAS_*` plus `PIN_CONFIG_DRIVE_STRENGTH` directly against GPIO/pad registers.
- **Risks:** Pinconf behavior depends on which controller flavor is probed; the same generic API fronts several distinct hardware layouts. The driver returns `-EINVAL` rather than repacking boolean arguments for some `pin_config_get()` bias queries, so callers must interpret the standard “requested config does not match hardware” pattern correctly.
- **Study notes:** This is the only file here that combines GPIO data path, IRQ path, and local pinconf registration in one driver.
