# Research: sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra114.c

Source group: `group-003065-3c3ffc6a1039`
Grouped report: `Docs/researches/groups/group-003065-3c3ffc6a1039_research.md`

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra114.c`
- Purpose: Tegra114 static pinmux database plus minimal platform driver wrapper that hands the database to `tegra_pinctrl_probe()`.
- Important symbols/configuration: large pin ID namespace split into GPIO-first and non-GPIO pins, one-pin arrays for every pingroup, drive-group arrays, Tegra114-specific mux enum and function-name table, `PINGROUP`/`DRV_PINGROUP` macros that encode register offsets and supported bits, `tegra114_groups[]`, and `tegra114_pinctrl` SoC descriptor.
- Dependencies: shared Tegra core/header; platform driver and OF matching on `"nvidia,tegra114-pinmux"`.
- Integration role: pure data layer describing Tegra114 register layout, mux alternatives, and drive-group membership so the generic Tegra core can expose a working driver.
- Risks: this file is table-heavy and correctness depends on register constants and alternate-function ordering matching hardware exactly. Empty drive groups (`drive_dev3_pins`, `drive_cec_pins`, etc.) are notable and may indicate intentionally unsupported or placeholder drive domains.
- Study notes: GPIO-capable pins are deliberately numbered first to align with the GPIO driver. Drive groups are modeled as separate pinctrl groups with no mux register, which the generic core recognizes through `mux_reg = -1`.
