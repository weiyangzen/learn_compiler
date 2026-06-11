# Research: sources/bpf-next/drivers/gpio/gpio-f7188x.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-f7188x.c`
Legacy Super-I/O GPIO driver for multiple Fintek/Nuvoton chips, discovered by probing config ports `0x2e`/`0x4e` at init time and creating one platform device plus one `gpio_chip` per static bank table. The key ABI is the Super-I/O register scheme (`superio_enter/select/inb/outb`), chip-specific bank layouts from `F7188X_GPIO_BANK`, and optional open-drain/push-pull control via `set_config`. Risks/study: it is global/singleton by design, uses direct config-port accesses on every GPIO op, and correctness depends on the hard-coded bank maps for each detected device id.
