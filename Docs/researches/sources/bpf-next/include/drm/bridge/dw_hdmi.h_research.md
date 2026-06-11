# Research: sources/bpf-next/include/drm/bridge/dw_hdmi.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/bridge/dw_hdmi.h`
- Purpose: platform-facing public header for Synopsys DesignWare HDMI bridge integration. It defines platform configuration tables, PHY callback contracts, audio control hooks, and the exported lifecycle/control entry points for `dw_hdmi`.
- Important symbols: `dw_hdmi_plat_data` is the central integration struct; it carries bus encoding, optional mode validation, audio callbacks, PHY callbacks/data, Synopsys PHY lookup tables (`dw_hdmi_mpll_config`, `dw_hdmi_curr_ctrl`, `dw_hdmi_phy_config`), and policy bits like `ycbcr_420_allowed` and `disable_cec`. `dw_hdmi_phy_ops` abstracts vendor PHY implementations. The input-format DOC block is effectively an ABI contract for valid media bus formats/YCbCr encodings.
- Dependencies/integration: depends on DRM core types (`drm_display_info`, `drm_display_mode`, `drm_encoder`, connector status enums), `regmap`, platform devices, and HDMI codec glue via `<sound/hdmi-codec.h>`. Platform drivers provide `dw_hdmi_plat_data` then call `dw_hdmi_probe()/bind()`.
- Risks: many callbacks are optional, so implementations must know which paths the core expects to be non-NULL. PHY tuning tables are resolution-indexed (`DW_HDMI_RES_*`); mismatched table coverage or clock bins would cause mode-specific failures. Audio state setters imply ordering sensitivity before `dw_hdmi_audio_enable()`.
- Study notes: distinguish generic core entry points (`probe/bind/remove/unbind/resume`) from platform-provided hooks; the bus-format helper `dw_hdmi_bus_fmt_is_420()` and TMDS ratio setter show where color format and clocking policy meet link programming.
