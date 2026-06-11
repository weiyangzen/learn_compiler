# Research: sources/bpf-next/drivers/gpio/gpio-74xx-mmio.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-74xx-mmio.c`
- Purpose: tiny platform/MMIO driver that wraps simple 74xx logic chips as fixed-direction GPIO banks using the generic MMIO GPIO helper.
- Important symbols/config: `mmio_74xx_gpio_ids[]` encodes both direction (`MMIO_74XX_DIR_IN`/`OUT`) and bit count in the `of_match_table` `.data`; probe initializes `gpio_generic_chip`, then overrides direction callbacks so input-only or output-only behavior matches the matched compatible.
- Dependencies/integration/risk/study notes: integration is almost entirely through `gpio_generic_chip_init()` and OF match data; there is no IRQ or debounce support; the driver assumes a straightforward data register width derived from bit count and does not model any per-chip timing or tristate nuances.
