# Research: sources/bpf-next/drivers/usb/phy/phy-tegra-usb.c

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-tegra-usb.c`
- Purpose: Tegra USB PHY driver covering UTMI, ULPI, and HSIC variants, with SoC-specific behavior split between Tegra20 and Tegra30+ via `tegra_phy_soc_config`.
- Important symbols/config: large register/bitfield map; `tegra_freq_table` derives PLL timing from `pll_u` parent rate; core paths are `utmi_phy_power_on/off()`, `ulpi_phy_power_on/off()`, `uhsic_phy_power_on/off()`, `tegra_usb_phy_init()/shutdown()`, and DT parsing in `utmi_phy_probe()`.
- Dependencies/integration: plugs into the legacy USB PHY framework through `usb_add_phy_dev()`, uses clocks/resets/regulators/GPIOs/regmap/OF, optionally binds PMC sleepwalk regmap via `nvidia,pmc`, and for ULPI creates an OTG ULPI PHY using `devm_otg_ulpi_create()` plus `ulpi_viewport_access_ops`.
- Risks/study notes: shared UTMI pad state is global (`utmip_pad_count`, `utmip_pad_lock`) and wake handling mutates the refcount in subtle ways; wake IRQ is dynamically requested/freed and shared with controller logic; ULPI wakeup is explicitly unsupported; many paths are register-order sensitive and depend on DT tuning properties being present and correct.
