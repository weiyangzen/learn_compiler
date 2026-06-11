# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_edid_parser.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_edid_parser.h`
- Purpose: header for the DMCU-backed EDID parser bridge.
- Important symbols/config: declares the three exported helpers for CEA block send/ack and AMD VSDB receive; depends only on `struct dc` from `core_types.h`.
- Dependencies/integration/risk: serves as a narrow interface boundary for other DC code that wants firmware parsing help. Study note: the header exposes no parser data structures, which reinforces that the real logic lives behind DMCU callbacks.
