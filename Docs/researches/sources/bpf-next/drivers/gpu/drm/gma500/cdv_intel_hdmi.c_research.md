# Research: sources/bpf-next/drivers/gpu/drm/gma500/cdv_intel_hdmi.c

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/cdv_intel_hdmi.c`
Purpose: Cedarview HDMI/DVI connector implementation with EDID detection, mode set/DPMS, save/restore, and scaling-mode property handling. Important symbols: `struct mid_intel_hdmi_priv`, `cdv_hdmi_mode_set`, `cdv_hdmi_detect`, `cdv_hdmi_get_modes`, `cdv_hdmi_mode_valid`, `cdv_hdmi_set_property`, and `cdv_hdmi_init()`. Dependencies/integration: uses `gma_i2c_create` for DDC, generic GMA encoder/connector helpers, and per-port register selection (`SDVOB`/`SDVOC`). Risks/study notes: connector type is `DVID` despite HDMI features, property handling string-compares `"scaling mode"`, and audio enablement is EDID-driven only.
