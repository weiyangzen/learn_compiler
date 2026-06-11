# Research: sources/bpf-next/drivers/gpu/drm/rockchip/inno_hdmi-rockchip.c

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/inno_hdmi-rockchip.c`
- Purpose: Rockchip wrapper for the Innosilicon HDMI controller used on older SoCs.
- Important symbols: `struct rockchip_inno_hdmi`, `inno_hdmi_rk3036_enable()`, `inno_hdmi_encoder_atomic_check()`, `inno_hdmi_rockchip_bind()`, per-SoC `inno_hdmi_plat_data`.
- Integration role: provides a DRM encoder and optional GRF polarity programming, then hands control to the generic `inno_hdmi_bind()` bridge core and a bridge connector.
- Dependencies: Innosilicon HDMI bridge core, DRM bridge connector/of helpers, syscon/regmap for rk3036-specific GRF access, Rockchip encoder helpers.
- Notable behavior: only the rk3036 path programs GRF HSYNC/VSYNC polarity bits on enable; rk3128 uses only PHY configuration data.
- Risks: `struct inno_hdmi_connector_state` is declared but unused in the visible file, suggesting either dead code scaffolding or reliance elsewhere. Error handling after `inno_hdmi_bind()` is minimal because most ownership is delegated to the common core.
- Study notes: this is a very thin adaptation layer; most real HDMI behavior is outside the visible file.
