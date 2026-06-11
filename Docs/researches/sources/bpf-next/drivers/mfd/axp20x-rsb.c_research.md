# Research: sources/bpf-next/drivers/mfd/axp20x-rsb.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/axp20x-rsb.c`
- Purpose: sunXi RSB transport frontend for AXP20x-family PMICs.
- Important symbols: `axp20x_rsb_probe()`, OF match table for RSB-capable variants, `devm_regmap_init_sunxi_rsb()`.
- Dependencies/config: requires `sunxi-rsb` bus support and shared `axp20x` core helpers.
- Integration role: mirrors the I2C frontend but binds to `struct sunxi_rsb_device`; initializes regmap over RSB then invokes common probe/remove helpers.
- Risks: only a subset of PMICs are exposed here; any bus-specific quirks must be handled in the RSB regmap backend, not this file.
- Study notes: this file confirms the AXP core is transport-agnostic once `regmap` and match data exist.
