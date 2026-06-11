# Research: sources/bpf-next/drivers/gpio/gpio-tb10x.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-tb10x.c`
- Purpose: Abilis TB10X GPIO driver built on `gpio_generic_chip`, with optional interrupt-controller support.
- Important symbols/config: `struct tb10x_gpio`, fixed register offsets, `gpio_generic_chip_init()` config, linear IRQ domain plus generic IRQ chip setup when `interrupt-controller` is present.
- Dependencies/integration: requires DT `abilis,ngpio`; optional IRQ cascade uses `platform_get_irq()`, `irq_domain_create_linear()`, and generic-chip helpers.
- Risks/study notes: IRQ type support is restricted to both-edge only; remove path manually tears down generic-chip/domain state, so lifetime handling is more brittle than newer fully-devm IRQ setups.
