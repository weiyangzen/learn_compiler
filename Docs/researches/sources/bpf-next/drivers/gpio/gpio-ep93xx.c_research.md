# Research: sources/bpf-next/drivers/gpio/gpio-ep93xx.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-ep93xx.c`
EP93xx GPIO driver built on `gpio_generic_chip`, with optional per-port interrupt support and software-shadowed interrupt configuration (`int_unmasked`, `int_enabled`, `int_type1/2`, `int_debounce`). It supports two IRQ topologies: shared A/B handlers using a request_irq path and F-port chained parent IRQs; both-edge is emulated by toggling polarity on ack, and debounce is exposed through `set_config`. Visible risk: if `ep93xx_setup_irqs()` fails, probe only logs via `dev_err_probe()` and still proceeds to register the GPIO chip, so GPIO and IRQ availability can diverge.
