# Research: sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra124.c

Source group: `group-003065-3c3ffc6a1039`
Grouped report: `Docs/researches/groups/group-003065-3c3ffc6a1039_research.md`

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra124.c`
- Purpose: Tegra124 static pinmux/pad-control database, including standard pin groups, drive groups, and one MIPI pad-control group, plus the Tegra124 platform driver wrapper.
- Important symbols/configuration: expanded GPIO/non-GPIO pin namespace, per-group pin arrays, Tegra124-specific mux enum/function table, `PINGROUP`/`DRV_PINGROUP` plus `MIPI_PAD_CTRL_PINGROUP` for bank-2 MIPI control, `tegra124_groups[]`, and `tegra124_pinctrl`.
- Dependencies: shared Tegra core/header; OF compatible `"nvidia,tegra124-pinmux"`.
- Integration role: SoC-specific description consumed by `tegra_pinctrl_probe()`. It extends the generic model to cover an additional bank for MIPI pad control and newer peripheral mux options like DP, SATA, PE/PE0/PE1.
- Risks: like Tegra114, correctness is table-driven and fragile to enum/order/register mismatches. The MIPI pad-control group omits many config fields and relies on the generic core tolerating sparse capability descriptions.
- Study notes: Tegra124 broadens the function matrix and introduces dedicated pad-control muxing (`mipi_pad_ctrl_dsi_b`) as just another `tegra_pingroup`, showing the flexibility of the common table format.
