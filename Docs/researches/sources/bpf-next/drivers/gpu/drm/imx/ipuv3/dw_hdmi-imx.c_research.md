# Research: sources/bpf-next/drivers/gpu/drm/imx/ipuv3/dw_hdmi-imx.c

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/dw_hdmi-imx.c`
- Purpose: i.MX6-specific wrapper around Synopsys DW-HDMI, adding SoC PHY/MPLL tables, mode validation, and DRM component binding.
- Important symbols/config: `imx_mpll_cfg`, `imx_cur_ctr`, `imx_phy_config`; `dw_hdmi_imx_encoder_enable()` selects the HDMI mux via `IOMUXC_GPR3`; `dw_hdmi_imx_atomic_check()` populates `imx_crtc_state`.
- Dependencies: DW-HDMI bridge core, syscon/regmap for IOMUXC GPR, DRM component framework, and `imx_drm_encoder_parse_of()`.
- Integration role: probe creates the DW-HDMI core instance and finds the downstream bridge; component bind later adds the encoder and attaches the bridge into the master DRM device.
- Risks: supported clock range is capped at 216 MHz even though comments note higher hardware capability; bind/probe split means lifetime/order bugs would show up as component failures.
- Study note: this file mostly adapts generic DW-HDMI to i.MX routing and timing metadata rather than implementing modeset itself.
