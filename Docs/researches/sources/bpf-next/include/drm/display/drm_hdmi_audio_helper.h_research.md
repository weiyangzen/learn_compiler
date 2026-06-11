# Research: sources/bpf-next/include/drm/display/drm_hdmi_audio_helper.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/display/drm_hdmi_audio_helper.h`
- Purpose: helper API for attaching HDMI audio capabilities to DRM connectors and notifying plug state changes.
- Important symbols: `drm_connector_hdmi_audio_init()` wires a connector to an HDMI codec device with channel/format/SPDIF capability metadata; `drm_connector_hdmi_audio_plugged_notify()` propagates hotplug state.
- Dependencies/integration: ties DRM connectors to a codec-side function table (`drm_connector_hdmi_audio_funcs`, defined elsewhere) and Linux `struct device`.
- Risks: capabilities passed here become user-visible/codec-visible contract; wrong `max_i2s_playback_channels`, `i2s_formats`, or `sound_dai_port` will misdescribe hardware.
- Study notes: this is connector-centric glue, not PCM-stream programming; it complements lower-level bridge-specific audio enable/disable hooks like those in `dw_hdmi.h`.
