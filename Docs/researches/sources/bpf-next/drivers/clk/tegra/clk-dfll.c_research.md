# Research: sources/bpf-next/drivers/clk/tegra/clk-dfll.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-dfll.c`
This is the main Tegra DFLL implementation: it models DFLL operating modes, runtime-PM sequencing, PMIC interfaces over I2C or PWM, LUT generation from OPP/regulator data, clock-framework integration, and an optional debugfs control surface. Key symbols are `struct tegra_dfll`, the register/bitfield blocks (`DFLL_*`), mode transitions (`dfll_enable/disable/lock/unlock`), rate request machinery (`dfll_calculate_rate_request()` / `dfll_set_frequency_request()`), and the exported probe/remove/suspend/resume entry points used by SoC shim drivers. Visible risks: several paths ignore `pm_runtime_get_sync()` return values, `dfll_clk_init_data` is a mutable global template reused per instance, and some `DFLL_OUTPUT_*` accesses use `dfll_readl/writel()` even though the comments say those registers are accessed through the I2C-side helpers.
