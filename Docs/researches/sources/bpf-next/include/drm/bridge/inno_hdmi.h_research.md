# Research: sources/bpf-next/include/drm/bridge/inno_hdmi.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/bridge/inno_hdmi.h`
- Purpose: public binding interface for an Innosilicon HDMI bridge.
- Important symbols: `inno_hdmi_plat_data` provides platform ops and PHY configuration tables; `inno_hdmi_phy_config` maps `pixelclock` to `pre_emphasis` and `voltage_level_control`. `inno_hdmi_plat_ops.enable()` is the only platform callback exposed here.
- Dependencies/integration: uses DRM encoder/mode types and generic `struct device`. Binding occurs through `inno_hdmi_bind()`.
- Risks: `phy_configs` and `default_phy_config` are mutable pointers, not `const`, so ownership and accidental modification are a concern. The very small callback surface suggests most policy is implicit in the implementation.
- Study notes: unlike DW HDMI headers, this API is intentionally narrow; signal tuning table selection by pixel clock appears to be the main platform responsibility.
