# Research: sources/bpf-next/drivers/dpll/zl3073x/i2c.c

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/i2c.c`
Purpose: I2C transport probe wrapper for the shared core driver. Important symbols/config: `zl3073x_i2c_probe()`, `devm_regmap_init_i2c()`, device-id and OF match tables, `module_i2c_driver()`. Integration/risk: nearly all logic is delegated to `core`; main study point is that transport drivers only provide bus-specific regmap setup and compatible strings.
