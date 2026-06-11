# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_validation.h

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_validation.h`
- Purpose: public validation/bandwidth API for the link subsystem.
- Important symbols: `link_validate_mode_timing`, `link_validate_dp_tunnel_bandwidth`, `dp_link_bandwidth_kbps`, `dp_required_hblank_size_bytes`.
- Dependencies: includes `link_service.h`.
- Integration role: exposes both policy entry points and reusable formula helpers to the wider display stack.
- Risks: callers need to supply consistent `dc_stream_state`, `dc_link`, and timing/audio parameter structs; the API does not enforce that.
- Study notes: this header marks the boundary between link capability policy and the runtime DPMS/detection code.
