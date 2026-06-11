# Research: sources/bpf-next/drivers/phy/ti/phy-da8xx-usb.c

Source group: `group-002991-4bd893d41e1e`
Grouped report: `Docs/researches/groups/group-002991-4bd893d41e1e_research.md`

## `sources/bpf-next/drivers/phy/ti/phy-da8xx-usb.c`
- Purpose: dual-PHY driver for TI DA8xx USB1.1 and USB2.0 blocks; exposes two PHY instances and controls suspend/power bits in CFGCHIP2 plus OTG mode override for USB2.
- Key symbols: `struct da8xx_usb_phy`, `da8xx_usb11_phy_power_on/off()`, `da8xx_usb20_phy_power_on/off()`, `da8xx_usb20_phy_set_mode()`, runtime PM callbacks toggling `CFGCHIP2_PHYPWRDN`, `CFGCHIP2_OTGPWRDN`, and waiting for `CFGCHIP2_PHYCLKGD`.
- Dependencies/integration/risk: depends on cfgchip syscon/regmap, two clocks (`usb1_clk48`, `usb0_clk48`), generic PHY framework, and optional non-DT lookup fallback via `phy_create_lookup()`. Notable risk is the asymmetric runtime-PM interaction where USB1.1 pins USB2.0 power via `pm_runtime_get_sync()` with limited error handling, and runtime PM is intentionally forbidden by default so power behavior depends on userspace/sysfs policy.
