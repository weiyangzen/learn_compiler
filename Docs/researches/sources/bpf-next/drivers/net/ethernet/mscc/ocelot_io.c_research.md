# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_io.c

Source group: `group-002599-37462a21dcdc`
Grouped report: `Docs/researches/groups/group-002599-37462a21dcdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_io.c`
- Purpose: thin regmap-backed register I/O layer for global, indexed, target-specific, and per-port register access, plus regfield/regmap initialization helpers.
- Important symbols/config: `__ocelot_{read,write,rmw}_ix`, `ocelot_port_{readl,writel,rmwl}`, `__ocelot_target_{read,write}_ix`, `ocelot_regfields_init`, `ocelot_regmap_init`.
- Dependencies/integration: relies on `ocelot_reg_to_target_addr`, `ocelot->targets`, `ocelot->map`, Linux regmap/regmap-field, and exported symbols used throughout the driver family.
- Behavior: all helpers derive target/address from encoded register IDs, then delegate to regmap MMIO ops; `ocelot_regfields_init()` converts logical `reg_field` descriptions into per-target regmap fields.
- Risks/study notes: `WARN_ON(!target)` does not abort access, so bad register encodings still fall through to regmap; `ocelot_regmap_config` is a single mutable static whose `.name` is overwritten per resource initialization.
