# Research: sources/bpf-next/drivers/gpu/drm/radeon/evergreen_hdmi.h

Source group: `group-001778-3dc1fd22f48b`
Grouped report: `Docs/researches/groups/group-001778-3dc1fd22f48b_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/evergreen_hdmi.h`
- Purpose: private interface for Evergreen HDMI/DP audio helpers used elsewhere in the Radeon driver.
- Important symbols/configuration: exposes prototypes for HDMI/DP enable, ACR update, AVI packet emission, speaker allocation, latency fields, DTO setup, color-depth control, packet setup, and mute control. Forward declarations keep coupling low at the header boundary.
- Dependencies: references DRM types (`drm_encoder`, `drm_connector`, `drm_display_mode`), Radeon display/audio types (`radeon_device`, `radeon_crtc`, `r600_audio_pin`, `radeon_hdmi_acr`), and CEA SAD data structures.
- Integration role: this header is the contract between display/audio control logic and the Evergreen-specific register programming in `evergreen_hdmi.c`.
- Risks: no inline documentation beyond names; callers must know the required `offset`, connector state, and AFMT lifetime rules. Prototype-only headers like this can drift silently if implementation assumptions change.
- Study notes: use it as an index into `evergreen_hdmi.c`; the API surface maps almost one-to-one to hardware programming steps.
