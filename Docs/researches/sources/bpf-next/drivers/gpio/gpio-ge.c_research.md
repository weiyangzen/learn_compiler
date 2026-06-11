# Research: sources/bpf-next/drivers/gpio/gpio-ge.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-ge.c`
Very small big-endian GPIO driver for GE FPGA-based devices, implemented with `gpio_generic_chip` only. DT match data provides `ngpio`, registers are fixed (`IN`, `OUT`, `DIRECT`), and probe simply maps the resource, initializes the generic chip, names it from the fwnode, and registers it. There is no IRQ support or controller-specific locking in this file, so it is primarily a thin integration shim.
