# Research: sources/bpf-next/drivers/phy/freescale/phy-fsl-imx8m-pcie.c

Source group: `group-002975-bd814b3aed9f`
Grouped report: `Docs/researches/groups/group-002975-bd814b3aed9f_research.md`

## `sources/bpf-next/drivers/phy/freescale/phy-fsl-imx8m-pcie.c`
Purpose: PCIe PHY driver for i.MX8MM and i.MX8MP, handling refclock pad mode, GPR control bits, resets, optional TX de-emphasis tuning, and PLL-ready polling.

Important symbols/configuration: `struct imx8_pcie_phy` stores MMIO base, ref clock, GPR regmap, resets, DT-selected `refclk_pad_mode`, optional `fsl,tx-deemph-gen1/gen2`, and `fsl,clkreq-unsupported`. `struct imx8_pcie_phy_drvdata` selects SoC-specific GPR compatible and variant. The main sequence is `imx8_pcie_phy_power_on()`.

Dependencies: generic PHY, clock framework, reset controls, MMIO polling, syscon GPR access via `syscon_regmap_lookup_by_compatible`, and DT bindings from `phy-imx8-pcie.h`.

Integration role: `probe` parses DT properties, gets the `"ref"` clock, GPR syscon, resets (`pciephy`, plus `perst` on IMX8MP), maps the PHY registers, creates the PHY, and registers an OF provider. `init/exit` only gate the reference clock; `power_on` performs the actual analog/refclock/reset sequencing and waits for `ANA_PLL_DONE`.

Risks: `imx8_pcie_phy_power_on()` unconditionally calls `reset_control_deassert(imx8_phy->perst)` even though `perst` is only acquired for IMX8MP; for IMX8MM this relies on reset APIs tolerating a `NULL` handle. The refclock pad behavior is heavily DT-driven, and wrong `fsl,refclk-pad-mode` values will misroute the clock. There is no explicit cleanup if PLL polling fails beyond returning the error.

Study notes: the critical integration surface is the interaction between PHY common registers and `IOMUXC_GPR14`. Separate the concerns: clock enable in `init`, analog/GPR sequencing in `power_on`, and board tuning via DT properties.
