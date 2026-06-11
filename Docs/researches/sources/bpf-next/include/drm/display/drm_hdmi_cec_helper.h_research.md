# Research: sources/bpf-next/include/drm/display/drm_hdmi_cec_helper.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/display/drm_hdmi_cec_helper.h`
- Purpose: helper API for binding HDMI CEC hardware to DRM connectors and delivering CEC TX/RX events.
- Important symbols: `drm_connector_hdmi_cec_funcs` defines the hardware ops contract (`init`, `uninit`, `enable`, `log_addr`, `transmit`). Registration and event APIs cover adapter creation, receive path, transmit completion, and optional notifier registration.
- Dependencies/integration: integrates DRM connectors with CEC core types (`cec_msg`) and Linux devices. The notifier helper is Kconfig-gated.
- Risks: TX completion APIs expose fine-grained error counters; drivers must report them accurately for CEC core behavior. Logical-address programming may be called multiple times, which hardware support must tolerate.
- Study notes: compare with DP AUX CEC support in `drm_dp_helper.h`; this is the native-HDMI side of the same feature area.
