# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_encoders.c

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_encoders.c`
- Purpose: legacy display encoder/connector helper code for linking DRM connectors and encoders and deriving panel/link properties.
- Important symbols/config: `amdgpu_link_encoder_connector()` attaches encoders to matching connectors by device bitmasks and initializes backlight for LCD-capable encoders. `amdgpu_encoder_set_active_device()` updates `active_device` based on the currently attached connector.
- Connector/encoder lookup: `amdgpu_get_connector_for_encoder()` prefers `active_device`; `amdgpu_get_connector_for_encoder_init()` falls back to any compatible connector; `amdgpu_get_external_encoder()` searches for a paired external encoder sharing device bits.
- Mode/link helpers: `amdgpu_encoder_get_dp_bridge_encoder_id()` exposes Travis/Nutmeg bridge IDs. `amdgpu_panel_mode_fixup()` rebuilds adjusted timings from the encoder’s `native_mode`. `amdgpu_dig_monitor_is_duallink()` decides single vs dual link based on connector type, HDMI status, DP sink type, and pixel clock thresholds.
- Dependencies: DRM mode objects and AMD-specific connector/encoder wrappers from `amdgpu_connectors.h`, `amdgpu_display.h`, AtomBIOS helpers.
- Risks/study notes: device-bitmask matching is simple but easy to misread; the code assumes connector iteration stability and legacy connector type semantics. Dual-link logic embeds clock thresholds directly, so any future connector nuance must be added here.
