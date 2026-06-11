# Research: sources/bpf-next/drivers/mfd/arizona-i2c.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/arizona-i2c.c`
- Purpose: I2C transport frontend for Arizona devices.
- Important symbols: `arizona_i2c_probe()`, type-to-regmap-config switch, OF/I2C ID tables, `arizona_dev_init()`/`arizona_dev_exit()` delegation.
- Dependencies/config: match data must map to a supported family and matching `*_i2c_regmap`; PM hooks reuse `arizona_pm_ops`.
- Integration role: allocates `struct arizona`, creates the I2C regmap, fills `type/dev/irq`, and hands off all real initialization to the shared core.
- Risks: only some device families are supported on I2C here; unsupported type or missing config becomes probe failure immediately.
- Study notes: this file intentionally contains almost no policy beyond transport/regmap selection.
