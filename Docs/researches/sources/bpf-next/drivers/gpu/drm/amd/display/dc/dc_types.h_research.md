# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_types.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_types.h`
- Purpose: umbrella DC type header that aggregates lower-level type headers and defines most shared runtime/state/config structures.
- Important symbols/config: `struct dc_context`, `struct dc_edid_caps`, `struct dsc_dec_dpcd_caps`, `struct psr_settings`, `struct replay_settings`, `struct dc_panel_config`, `enum dc_link_encoding_format`, `enum mall_stream_type`, and many enums/structs for EDID, audio, power, PSR, Replay, LUT memory, validation, and tunnel bandwidth.
- Dependencies/integration/risk: includes nearly every foundational type header (`dc_dp_types.h`, `dc_hdmi_types.h`, `dc_hw_types.h`, etc.), making it a high-fanout dependency nexus. Risks are compile coupling, layered-abstraction leakage, and many bitfield-heavy structs that effectively behave like internal ABI contracts.
