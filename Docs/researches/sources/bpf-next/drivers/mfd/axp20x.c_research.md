# Research: sources/bpf-next/drivers/mfd/axp20x.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/axp20x.c`
- Purpose: main MFD core for the large AXP15x/20x/22x/28x/31x/71x/80x/15060 family, defining regmaps, IRQ maps, child-cell topologies, poweroff handling, and variant selection.
- Important symbols: per-variant regmap access tables/configs, large `regmap_irq`/`regmap_irq_chip` tables, many child-cell arrays, `axp20x_match_device()`, `axp20x_device_probe()`, `axp20x_power_off()`.
- Dependencies/config: variant comes from bus/frontend match data; uses `regmap`, `regmap-irq`, MFD, OF properties for AXP806 mode and special no-IRQ behaviors, reboot/poweroff framework.
- Integration role: selects model-specific regmap/IRQ/cell layout, optionally falls back to regulator-only children when no IRQ is wired, programs AXP806 address-extension mode, installs regmap-irq, adds child devices, and registers a power-off handler for most variants.
- Risks: this file encodes a large amount of silicon-specific behavior and several special cases; mismatched variant data would misconfigure both regmap accessibility and IRQ decoding; no-IRQ fallback silently drops functionality.
- Study notes: the structure is highly table-driven; understanding a variant means tracing `match_device()` to its regmap config, IRQ chip, and cell list.
