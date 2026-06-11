# Research: sources/bpf-next/drivers/gpio/gpio-exar.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-exar.c`
GPIO child driver for Exar XR17V35X UART PCI chips, using the parent UART BAR mapping and a regmap to access MPIO select/level registers. `exar_gpio_chip` computes register/bit locations from `first_pin`, supports cascaded secondary devices by doubling `ngpio` and adding `cascaded_offset`, and registers a simple get/set/direction `gpio_chip`. Integration depends on the parent PCI UART driver having already mapped BAR0 and instantiated this platform device; no IRQ support is present here.
