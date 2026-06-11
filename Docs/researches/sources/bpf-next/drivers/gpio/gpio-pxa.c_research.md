# Research: sources/bpf-next/drivers/gpio/gpio-pxa.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-pxa.c`
Legacy PXA/MMP GPIO bank driver spanning many SoC variants, with per-bank MMIO register blocks, a legacy IRQ domain, direct IRQ handlers for GPIO0/1, and a muxed demux handler for the rest. The central abstractions are `struct pxa_gpio_bank` (edge masks, per-bank save state) and `struct pxa_gpio_chip` (gpiochip, IRQ domain, optional wake hook), plus SoC-specific quirks like inverted direction bits for PXA26x GPIO86-89 and “occupied” alternate-function detection. Integration covers both platform-data and DT probing, syscore suspend/resume, and optional pinctrl direction helpers; the main study note is that the driver assumes a global singleton (`pxa_gpio_chip`, `gpio_type`, `irq_base`), which makes the design very legacy and not obviously multi-instance safe.
