# Research: sources/bpf-next/include/drm/display/drm_hdmi_state_helper.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/display/drm_hdmi_state_helper.h`
- Purpose: HDMI-specific connector atomic-state helper surface.
- Important symbols: connector reset/check helpers, audio infoframe update/clear, bulk infoframe update, hotplug/force handling, and `drm_hdmi_connector_mode_valid()`.
- Dependencies/integration: operates on DRM atomic state, connectors, connector state, display modes, and HDMI audio infoframe structures.
- Risks: this is state-machine glue; drivers relying on it must honor the expected ordering between connector reset, validation, infoframe updates, and hotplug propagation.
- Study notes: pair this with `drm_hdmi_helper.h`: state helper manages when connector HDMI state changes; HDMI helper computes the actual frame contents and clocks.
