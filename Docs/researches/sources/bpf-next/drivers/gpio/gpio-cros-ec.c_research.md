# Research: sources/bpf-next/drivers/gpio/gpio-cros-ec.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-cros-ec.c`
ChromeOS EC GPIO driver that proxies GPIO get/set/info requests over the EC command protocol instead of local registers. Probe asks the EC for `ngpio` and all line names, prefixes them with `EC:`, and registers a sleeping `gpio_chip` whose value/direction queries use `EC_CMD_GPIO_GET` and whose writes use `EC_CMD_GPIO_SET`. Integration depends on `cros_ec_cmd()`, parent protocol device wiring, and EC protocol version 1 subcommands; study note is that there is no local direction control and writes are only valid when the system/EC policy allows them.
