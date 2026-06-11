# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_hdmi.c

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_hdmi.c`
- Purpose: DRM encoder bridge that programs Meson-side HDMI/VENC/VCLK routing in front of the DW HDMI transceiver bridge, including CEC notifier hookup and bus-format negotiation.
- Key symbols/config: `struct meson_encoder_hdmi`, `meson_encoder_hdmi_set_vclk()`, mode validation, atomic enable/disable, input bus format negotiation, HDR metadata-triggered mode change, HPD/CEC handling, and probe/remove.
- Dependencies/integration: Sits upstream of `meson_dw_hdmi.c`; uses `meson_venc_hdmi_mode_set`, `meson_vclk_setup`, VPU HDMI format/setting registers, DT graph port 1, `drm_bridge_connector`, and CEC notifier APIs. It relies on bridge state `output_bus_cfg.format` to choose YUV444/422/420 output wiring.
- Risks/study notes: Clock calculations combine VIC, YUV420 halving, double-clock interlaced modes, and VENC repetition; this is a high-risk area for off-by-two mistakes. Connector is forced to `max_bpc 8` and `ycbcr_420_allowed = true`. EDID-to-CEC physical address handling is explicitly marked FIXME because it re-reads EDID in HPD notify instead of using canonical connector update flow.
