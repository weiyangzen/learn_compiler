# Research: sources/bpf-next/include/drm/display/drm_dp_dual_mode_helper.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/display/drm_dp_dual_mode_helper.h`
- Purpose: helper API for DP++ dual-mode adapters and LSPCON devices accessed over DDC/I2C.
- Important symbols: register offsets for adapter ID/capability/control, `enum drm_dp_dual_mode_type`, `enum drm_lspcon_mode`, raw read/write helpers, detection, max-TMDS query, TMDS output control, and LSPCON mode getters/setters.
- Dependencies/integration: uses `i2c_adapter`, `drm_device`, and device-type logging/policy in higher-level HDMI/DP bridge code.
- Risks: detection must account for ambiguous “unknown/type1 DVI” cases; the header documents that some fields are optional by adapter generation. LSPCON uses a reserved bit (`DP_DUAL_MODE_TYPE_HAS_DPCD`) for extra semantics, so generic adapter code must be careful.
- Study notes: distinguish passive DP++ adapters from active LSPCON protocol converters; both share the same register space here but have different feature surfaces.
