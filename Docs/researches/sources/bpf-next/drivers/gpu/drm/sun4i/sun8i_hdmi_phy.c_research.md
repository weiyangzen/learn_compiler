# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_hdmi_phy.c

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_hdmi_phy.c`
Purpose: Allwinner HDMI PHY driver covering multiple PHY generations, with two programming styles: custom `dw_hdmi_phy_ops` for A83T/H3-family PHYs and static MPLL/current/phy-config tables for H6. Important paths are `sun8i_hdmi_phy_init_*()`, `sun8i_*_hdmi_phy_config()`, `sun8i_hdmi_phy_init()/deinit()`, and `sun8i_hdmi_phy_set_ops()`.
Dependencies/integration: probe registers the PHY platform device, `sun8i_dw_hdmi` later grabs it by DT phandle and hands its ops/data into `dw_hdmi`. Risks/study notes: this file is dense with BSP-derived magic values and delay-sensitive analog sequencing; H3 init ignores the return of the calibration poll in the visible code, and `sun8i_hdmi_phy_init()` creates the optional PHY clock during init rather than probe, making bring-up order worth tracing carefully.
