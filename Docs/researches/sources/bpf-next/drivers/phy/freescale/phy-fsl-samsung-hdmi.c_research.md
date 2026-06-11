# Research: sources/bpf-next/drivers/phy/freescale/phy-fsl-samsung-hdmi.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/freescale/phy-fsl-samsung-hdmi.c`
- Purpose: i.MX8MP Samsung HDMI 2.0 PHY clock/PLL driver. It doubles as a clock provider, choosing or calculating PHY PLL dividers for requested pixel clocks and programming the PHY over APB-style byte registers.
- Important symbols/configuration: `struct phy_config`, `phy_pll_cfg[]`, `calculated_phy_pll_cfg`, `fsl_samsung_hdmi_phy_find_pms()`, `fsl_samsung_hdmi_phy_find_settings()`, `fsl_samsung_hdmi_phy_configure()`, and `phy_clk_ops`. `cur_cfg` caches the active rate for resume/recalc.
- Dependencies/integration: Uses APB and ref clocks, runtime PM, device-tree clock provider registration via `of_clk_add_hw_provider()`, and polling for `REG34_PLL_LOCK`. Consumers request `hdmi_pclk` rather than a generic PHY handle.
- Risks/study notes: `fsl_samsung_hdmi_phy_lookup_rate()` assumes the lookup loop found at least one entry; rate-range guards in `find_settings()` are what keep it safe. Integer-divider PMS search is approximate and constrained by undocumented/partially documented PLL rules. Resume replays the last configuration.
