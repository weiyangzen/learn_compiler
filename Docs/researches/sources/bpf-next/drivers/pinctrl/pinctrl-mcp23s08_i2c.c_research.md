# Research: sources/bpf-next/drivers/pinctrl/pinctrl-mcp23s08_i2c.c

Source group: `group-003020-1b65ca7d3580`
Grouped report: `Docs/researches/groups/group-003020-1b65ca7d3580_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-mcp23s08_i2c.c`
- Purpose: I2C transport frontend for the MCP23008/23017/23018 family. It allocates the shared state, selects per-chip metadata, initializes an I2C regmap, and delegates setup to the common core.
- Important symbols/config: `mcp230xx_probe()`, variant descriptors `mcp23008_i2c` / `mcp23017_i2c` / `mcp23018_i2c`, I2C ID table, OF match table, and `subsys_initcall()` registration ordering.
- Dependencies/integration: uses `i2c_get_match_data()`, `devm_regmap_init_i2c()`, and `mcp23s08_probe_one()`. OF compatibles include both current `microchip,*` and deprecated `mcp,*` aliases.
- Risks/study notes: the file is intentionally thin; almost all functional behavior lives in the common core, so debugging transport-independent issues should start there.
