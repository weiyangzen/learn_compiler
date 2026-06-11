# Research: sources/bpf-next/drivers/mfd/da9062-core.c

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/da9062-core.c`
- Purpose: combined core, IRQ, regmap-access, and I2C probe driver for DA9061/DA9062 PMICs.
- Important symbols/config: separate IRQ maps (`da9061_irqs`, `da9062_irqs`), separate `mfd_cell` arrays for IRQ/no-IRQ cases, and separate paged `regmap_config` tables for DA9061 vs DA9062 using `regmap_range_cfg` with page select register `DA9062AA_PAGE_CON`.
- Dependencies/integration: probe chooses chip type from OF/I2C match data, enters two-wire I2C mode by clearing `DA9062AA_TWOWIRE_TO_MASK` when full I2C is available, clears fault log, validates device and variant IDs, optionally programs IRQ polarity from the parent IRQ trigger type, and populates MFD children.
- Risks: `da9062_i2c_remove()` unconditionally calls `regmap_del_irq_chip(i2c->irq, chip->regmap_irq)` even when no IRQ chip may have been added; `da9062_configure_irq_type()` returns an `int`-like regmap status through a `u32` return type; very large manual range tables are easy to desynchronize from datasheets.
- Study notes: good example of regmap paging plus per-variant access tables; DA9061 and DA9062 share a transport/probe path but diverge in child inventory and accessible register map.
