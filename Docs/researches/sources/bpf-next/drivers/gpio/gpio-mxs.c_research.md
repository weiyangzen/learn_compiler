# Research: sources/bpf-next/drivers/gpio/gpio-mxs.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-mxs.c`
- Purpose: i.MX23/i.MX28 GPIO driver with one 32-line port per instance, generic GPIO MMIO handling, and per-port chained parent IRQs.
- Important symbols/configuration: SoC-dependent offset macros (`PINCTRL_DOUT/DIN/DOE/...`); `mxs_gpio_set_irq_type()` and `mxs_flip_edge()` implement trigger configuration and both-edge emulation; generic IRQ chip with separate level and edge chip types.
- Dependencies/integration: OF platform driver; all ports share one pinctrl MMIO base, cached in a static `base`; legacy IRQ domain assigns 32 IRQs per port.
- Risks/study notes: both-edge interrupts are emulated by toggling polarity after each event; because the shared MMIO base is static and mapped once, probe/error handling is more global than per-port; registration uses plain `gpiochip_add_data()` rather than a devm helper.
