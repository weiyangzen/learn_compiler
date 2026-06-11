# Research: sources/bpf-next/drivers/mfd/wm831x-i2c.c

Source group: `group-002298-5c39d5f5ee8e`
Grouped report: `Docs/researches/groups/group-002298-5c39d5f5ee8e_research.md`

## `sources/bpf-next/drivers/mfd/wm831x-i2c.c`
- Purpose: thin I2C transport/binding layer for WM831x devices.
- Important symbols/config: `wm831x_i2c_probe()` resolves the variant from `i2c_get_match_data()`, allocates `struct wm831x`, initializes regmap with `wm831x_regmap_config`, copies platform data, then calls `wm831x_device_init()`; `wm831x_pm_ops` wires `.suspend` and `.poweroff`.
- Dependencies/integration: depends directly on `wm831x_of_match`, `wm831x_regmap_config`, and `wm831x_device_init()` from the core file; uses devm allocation/regmap lifetime management.
- Risks: no explicit remove path is visible here, so cleanup relies on devm plus core teardown; probe fails hard if match data is missing even if the I2C ID matched unexpectedly.
- Study notes: this file contains no hardware policy beyond bus binding; all functional behavior lives in the shared core.
