# Research: sources/bpf-next/drivers/gpio/gpio-elkhartlake.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-elkhartlake.c`
Thin auxiliary-bus wrapper that instantiates Intel EHL PSE GPIO through the shared Tangier GPIO implementation. Probe obtains `ehl_pse_io_data` platform data, maps the resource, sets controller-specific wake register offsets and `ngpio=30`, then calls `devm_tng_gpio_probe()`. Main dependency and study point is external `gpio-tangier.h`/`GPIO_TANGIER` namespace behavior; this file itself mostly supplies bus glue and SoC constants.
