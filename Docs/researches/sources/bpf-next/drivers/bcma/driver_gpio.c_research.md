# Research: sources/bpf-next/drivers/bcma/driver_gpio.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/bcma/driver_gpio.c`
- Purpose: GPIO controller and optional IRQ support for BCMA ChipCommon GPIOs.
- Important symbols/config: gpio-chip callbacks (`get/set/direction_*`, `request/free`), optional IRQ chip/handler under built-in BCM47XX/BCM_5301X configs, `bcma_gpio_init()/unregister()`.
- Dependencies: gpiolib, IRQ core, BCMA ChipCommon GPIO register helpers, firmware-node exposure via `dev_fwnode(&cc->core->dev)`.
- Integration role: registers the ChipCommon GPIO block as a Linux GPIO controller and, on SoC builds, maps the parent BCMA IRQ to per-GPIO interrupts.
- Risks/study notes: IRQ support is compile-time and topology-dependent; `request()` unconditionally forces ChipCommon ownership, clears pulldown, and enables pullup, so policy is baked into the driver; GPIO numbering is absolute for some built-in/SoC cases and dynamic otherwise.
