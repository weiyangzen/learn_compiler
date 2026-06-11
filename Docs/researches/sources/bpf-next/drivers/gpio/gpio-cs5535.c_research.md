# Research: sources/bpf-next/drivers/gpio/gpio-cs5535.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-cs5535.c`
AMD CS5535/CS5536 GPIO driver plus exported helper API for other kernel users (`cs5535_gpio_set/clear/isset/set_irq/setup_event`). The generic `gpio_chip` side masks unavailable pins with the module parameter `mask`, manages low/high bank errata writes, and operates on I/O-port resources rather than MMIO. Major visible risk: the exported helpers use the file-scope singleton `cs5535_gpio_chip`, while probe allocates and registers a separate `priv` instance, so the code shown has a split-state hazard that is important to verify in surrounding tree context.
