# Research: sources/bpf-next/drivers/phy/freescale/phy-fsl-imx8-mipi-dphy.c

Source group: `group-002975-bd814b3aed9f`
Grouped report: `Docs/researches/groups/group-002975-bd814b3aed9f_research.md`

## `sources/bpf-next/drivers/phy/freescale/phy-fsl-imx8-mipi-dphy.c`
Purpose: Mixel DPHY driver for i.MX8, supporting either pure MIPI D-PHY (i.MX8MQ) or combo LVDS/DPHY mode (i.MX8QXP) through one PHY implementation.

Important symbols/configuration: `struct mixel_dphy_priv` holds computed timing/PLL config, regmaps, ref clock, SCU IPC handle, combo/LVDS state, and PHY ID. `mixel_dphy_config_from_opts()` converts `phy_configure_opts_mipi_dphy` into PLL parameters `cm/cn/co` and lane timing registers. `mixel_dphy_configure_lvds_phy()` handles the combo path, programming LVDS pads via a syscon regmap and SCU controls. `mixel_dphy_devdata` abstracts SoC-specific register addresses and whether the PHY is combo-capable.

Dependencies: generic PHY, regmap-mmio, common clock, syscon, OF aliasing, SCU firmware IPC (`imx_sc_misc_set_control`) for combo mode, and PHY configure/validate APIs for MIPI DPHY and LVDS. Combo mode also depends on `fsl,syscon` and a `mipi-dphy` alias ID.

Integration role: `probe` maps the DPHY block, gets the `phy_ref` clock, optionally acquires LVDS syscon and SCU handle, creates one PHY, and registers a provider. Runtime behavior is mode-dependent: `set_mode()` switches SCU mode for combo hardware, `configure()` fills registers from PHY framework opts, and `power_on()` enables the ref clock then sequences PLL/DPHY or LVDS enable and lock polling.

Risks: timing/PLL math is dense and sensitive to clock rates; failures are mostly runtime validation errors. Combo-mode support is strict: combo hardware rejects MIPI mode in `set_mode()`, which is intentional per visible code but easy to misread. The code mixes `dev_get_drvdata(phy->dev.parent)` and `phy_get_drvdata(phy)` access patterns, so future refactors need care.

Study notes: read `mixel_dphy_config_from_opts()` first; it explains most of the driver’s value. Then follow `configure`, `set_mode`, and the two `power_on_*` paths. The `CM/CN/CO` macros encode vendor-specific PLL register packing.
