# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_stream_defs.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_stream_defs.c`
- Purpose: concrete stream-definition tables for all supported firmware command and static-context payloads.
- Important symbols: `PVR_STREAM_DEF*` helper macros, `pvr_cmd_geom_stream`, `pvr_cmd_frag_stream`, `pvr_cmd_compute_stream`, `pvr_cmd_transfer_stream`, `pvr_static_render_context_state_stream`, `pvr_static_compute_context_state_stream`.
- Dependencies: firmware/client struct layouts from `pvr_rogue_fwif_client.h`, extension-header constants from `pvr_rogue_fwif_stream.h`, device feature names from `pvr_device_info.h`.
- Integration role: this is the stream ABI manifest: it fixes field order, width, feature-conditional presence, and quirk-specific extension payloads for parser consumption.
- Risks: comments explicitly require append-only evolution of existing stream order; implicit alignment/padding in packed streams must be managed manually.
- Study notes: BRN47217/49927 support is implemented as extension records rather than inline fields, and compute streams use `NOT_FEATURE` to switch between queue and ctrl-stream layouts.
