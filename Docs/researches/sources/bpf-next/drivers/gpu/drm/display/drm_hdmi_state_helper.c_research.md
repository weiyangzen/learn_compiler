# Research: sources/bpf-next/drivers/gpu/drm/display/drm_hdmi_state_helper.c

Source group: `group-001625-9c4565ad80ce`
Grouped report: `Docs/researches/groups/group-001625-9c4565ad80ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/display/drm_hdmi_state_helper.c`
- Purpose: high-level atomic/KMS HDMI connector helper implementing state reset, automatic format/bpc selection, infoframe generation/writing, and hotplug-driven EDID/audio/CEC updates.
- Important symbols: `__drm_atomic_helper_connector_hdmi_reset()`, `drm_atomic_helper_connector_hdmi_check()`, `drm_hdmi_connector_mode_valid()`, `drm_atomic_helper_connector_hdmi_update_infoframes()`, `drm_atomic_helper_connector_hdmi_update_audio_infoframe()`, `drm_atomic_helper_connector_hdmi_hotplug()`, `drm_atomic_helper_connector_hdmi_force()`.
- Dependencies/integration: sits on top of `drm_hdmi_helper.c`, audio/CEC helper APIs, EDID helpers, and per-connector `hdmi.funcs` for infoframe I/O, EDID reads, SPD/HDR/AVI/HDMI VSIF handling, and TMDS-rate validation.
- Configuration logic: `hdmi_compute_config()` currently auto-tries RGB444 first, then optionally YCbCr420 if RGB fails and `connector->ycbcr_420_allowed` is true. Support-check code exists for YCbCr422/YCbCr444 (`sink_supports_format_bpc()`), but auto-selection does not currently try them.
- Risks: several behaviors are explicitly partial. `hdmi_generate_avi_infoframe()` notes quantization handling is wrong for YUV. Hotplug path has TODOs for SCDC/scrambler restore. Audio infoframes are owned separately under `connector->hdmi.infoframes.audio`, so ALSA and atomic modeset paths must stay synchronized.
- State transitions: `drm_atomic_helper_connector_hdmi_check()` recomputes derived output format, `output_bpc`, `tmds_char_rate`, limited-range flag, and generated infoframes; if broadcast RGB / output format / output bpc changed, it forces `crtc_state->mode_changed = true`.
- Study notes: this file is the main policy layer for HDMI connectors. The runtime write path is `write_or_clear_infoframe()` under `connector->hdmi.infoframes.lock`, while hotplug updates call EDID refresh plus `drm_connector_hdmi_audio_plugged_notify()` and connector CEC physical-address helpers.
