# Research: sources/bpf-next/include/drm/drm_connector.h

Source group: `group-003716-667ffd2f65d2`
Grouped report: `Docs/researches/groups/group-003716-667ffd2f65d2_research.md`

## `sources/bpf-next/include/drm/drm_connector.h`
- Purpose: central connector framework header. It defines connector status/registration/state enums, sink capability data structures, connector atomic state, HDMI/CEC/audio substructures, the main `drm_connector` object, connector vtables, property helpers, registration/lookup/lifetime APIs, and connector iteration utilities.
- Important symbols: large enum/data surface including `drm_connector_status`, `drm_connector_registration_state`, TV mode enums, HDMI/DP colorspace/output-format enums, `drm_display_info`, `drm_connector_state`, `drm_connector_hdmi_funcs`, `drm_connector_funcs`, `drm_cmdline_mode`, and the full `drm_connector` struct with registration state, mode lists, display info, property pointers, EDID fields, current atomic state, HDMI/CEC helpers, and tiling metadata.
- Dependencies: includes Linux list/llist/HDMI/notifier helpers, DRM mode-object/property/util headers, and UAPI mode definitions. It forward-declares many DRM subsystems: panel, encoder, privacy screen, EDID, I2C, codec params, etc.
- Integration role: connectors are the DRM representation of sinks/outputs. This header is the integration point for EDID parsing, HDMI/DP feature exposure, privacy screen controls, tiling, audio/CEC, property registration, command-line mode overrides, and atomic connector state duplication/validation.
- Risks: very stateful object with multiple lock domains. Comments explicitly distinguish fields protected by `mode_config.mutex`, connector `mutex`, `connection_mutex`, `eld_mutex`, and override mutexes. Registration state restricts legal post-unregister operations. Atomic drivers must implement state duplication/destruction correctly, and must fill `best_encoder` for correct IOCTL reporting. Many properties become user-visible ABI once attached.
- Study notes: this header is the public face of KMS sink management. For focused reading, break it into layers: sink capability data (`drm_display_info`), mutable transaction state (`drm_connector_state`), hardware-control vtables (`drm_connector_funcs`/HDMI funcs), then the long-lived runtime object (`drm_connector`).
