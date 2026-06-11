# Research: sources/bpf-next/drivers/clk/tegra/clk-device.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-device.c`
Provides a virtual platform driver that tracks a clock’s rate and mirrors it into a core power-domain performance state using OPP tables. `struct tegra_clk_device` stores the target `clk_hw`, a notifier, and a mutex; notifier callbacks adjust the genpd pstate before/after rate changes, while probe initializes OPP data and synchronizes current pstate to current clock rate. Integration role is power-domain coordination for independent PLL/system clocks; it depends on `pm_domain`, OPP support, runtime PM, and a parent clock driver that already enabled runtime PM on the device.
