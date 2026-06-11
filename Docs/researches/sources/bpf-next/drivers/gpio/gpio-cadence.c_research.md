# Research: sources/bpf-next/drivers/gpio/gpio-cadence.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-cadence.c`
Cadence 32-bit GPIO MMIO driver with optional irqchip and an AX3000 quirk that skips Linux-side pin initialization. `cdns_gpio_chip` wraps a `gpio_generic_chip`, keeps original bypass state, and programs IRQ type/mask via controller-specific registers; probe also honors `ngpios` and enables a peripheral clock. Integration is platform/DT (`cdns,gpio-r1p02`, `axiado,ax3000-gpio`), generic gpiolib helpers, and `gpio_irq_chip`; risk areas are the `skip_init` path preserving boot firmware state and the hard limit of 32 GPIOs/one parent IRQ.
