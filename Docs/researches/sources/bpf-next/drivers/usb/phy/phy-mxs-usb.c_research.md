# Research: sources/bpf-next/drivers/usb/phy/phy-mxs-usb.c

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-mxs-usb.c`
- Purpose: Freescale/NXP MXS USB PHY driver with extensive SoC-variant handling, charger detection, suspend/wakeup control, TX calibration, and optional anatop/SIM integration.
- Important symbols: `struct mxs_phy`, per-SoC `mxs_phy_data` flags, `mxs_phy_hw_init`, `mxs_phy_suspend`, `mxs_phy_set_wakeup`, `mxs_phy_charger_detect`, `mxs_phy_probe`.
- Dependencies/configuration: depends on MMIO, clocks, optional `phy-3p0` regulator, syscon regmaps for `fsl,anatop` or `nxp,sim`, DT alias `"usbphy"`, and multiple compatible strings mapping to variant flags.
- Integration role: registers a USB2 PHY and hides substantial hardware quirks: PLL control on imx7ulp, IP fix bits, charger detection, line disconnect without VBUS, wakeup signaling, and suspend policy differences between SoCs.
- Risks: behavior is highly variant-dependent and timing-sensitive. Several helper paths assume anatop presence; others silently no-op if absent. Charger detection only works when the relevant anatop registers exist. Suspend/resume handles low-speed links specially.
- Study notes: read the variant flags first; they explain why later code branches. Then follow `mxs_phy_hw_init()`, `mxs_phy_suspend()`, and `mxs_phy_charger_detect()`.
