# Research: sources/bpf-next/include/linux/mfd/axp20x.h

Source group: `group-003774-7007ae947668`
Grouped report: `Docs/researches/groups/group-003774-7007ae947668_research.md`

## `sources/bpf-next/include/linux/mfd/axp20x.h`
- Purpose: umbrella public header for the X-Powers AXP PMIC family, spanning many chips, with register maps, regulator IDs, IRQ numbers, device struct, and core helper APIs.
- Important symbols: `enum axp20x_variants`; very large family-specific register macro set (`AXP152_*`, `AXP20X_*`, `AXP22X_*`, `AXP717_*`, `AXP806_*`, `AXP15060_*`, etc.); regulator-ID enums per chip; IRQ enums per chip family; `struct axp20x_dev`; inline helper `axp20x_read_variable_width()`.
- Dependencies/integration: depends on `regmap`; this header is the central contract between the AXP core and all children (regulator, power-supply, GPIO, fuel gauge, input, USB/BC, etc.). `axp20x_match_device()`, `axp20x_device_probe()`, and `axp20x_device_remove()` are the exported MFD lifecycle hooks.
- Risks: the file mixes many families in one namespace, so wrong-chip register reuse is easy. IRQ numbering intentionally breaks bit order in places to prioritize key events, so consumers must treat enum values as logical IDs, not raw bit positions. The variable-width read helper assumes a simple big-endian two-register layout and no locking beyond regmap.
- Study notes: first classify content by family, then by subsystem. The main architectural pattern is: detect variant, install per-variant `regmap_cfg` and `regmap_irq_chip`, then expose child `mfd_cell`s.
