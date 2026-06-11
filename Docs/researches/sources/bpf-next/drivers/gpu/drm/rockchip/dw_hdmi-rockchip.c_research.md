# Research: sources/bpf-next/drivers/gpu/drm/rockchip/dw_hdmi-rockchip.c

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/dw_hdmi-rockchip.c`
- Purpose: Rockchip glue for Synopsys DW HDMI, handling encoder routing, mode validation against available clocks/PHY, optional generic PHY integration, and SoC-specific HPD/GRF quirks.
- Important symbols: `struct rockchip_hdmi`, `rockchip_hdmi_parse_dt()`, `dw_hdmi_rockchip_mode_valid()`, encoder helper callbacks, `dw_hdmi_rockchip_genphy_init()/disable()`, SoC-specific `dw_hdmi_phy_ops`, per-SoC `dw_hdmi_plat_data`.
- Integration role: adapts the generic `dw_hdmi` core to several Rockchip SoCs via per-compatible data tables for GRF routing, TMDS limits, PHY config tables, and HPD handling.
- Dependencies: DW HDMI bridge core, DRM EDID/of/probe helpers, syscon/regmap, optional external PHY, regulators, clocks, Rockchip encoder helpers.
- Notable behavior: older SoCs use internal Synopsys PHY tables (`rockchip_mpll_cfg`, `rockchip_cur_ctr`, `rockchip_phy_config`), while others route through vendor PHYs via generic PHY ops.
- Risks: some flows assume `ref_clk` exists and can be retuned in `mode_set()`. GRF routing depends on active endpoint ID and optional `grf_clk`. HPD pin setup is SoC-specific and easy to break when adding new variants.
- Study notes: the file is primarily table-driven; most complexity lies in per-SoC platform data rather than control flow.
