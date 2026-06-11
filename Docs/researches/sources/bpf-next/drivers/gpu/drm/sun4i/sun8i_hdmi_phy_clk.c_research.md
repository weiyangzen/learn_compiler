# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_hdmi_phy_clk.c

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_hdmi_phy_clk.c`
Purpose: custom clock provider for PHY-internal PLL predivision and parent selection, exposing a logical `hdmi-phy-clk` over `PLL_CFG1/2` fields. Key logic is `sun8i_phy_clk_determine_rate()`, `sun8i_phy_clk_set_rate()`, and parent get/set helpers.
Dependencies/integration: used only on PHY variants with `has_phy_clk`; created from `sun8i_hdmi_phy_init()`. Risks/study notes: rate selection is simple integer predivision up to 16, and it assumes the parent PLL sources are stable/available via the PHY variant’s clock names.
