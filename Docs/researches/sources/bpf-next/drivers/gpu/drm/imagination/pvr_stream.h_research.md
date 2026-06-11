# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_stream.h

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_stream.h`
- Purpose: public description of the stream-parsing schema used by `pvr_stream.c`.
- Important symbols: `enum pvr_stream_type`, `enum pvr_stream_size`, `PVR_FEATURE_NOT`, `PVR_FEATURE_NONE`, `struct pvr_stream_def`, `struct pvr_stream_ext_def`, `struct pvr_stream_ext_header`, `struct pvr_stream_cmd_defs`.
- Dependencies: forward declaration of `struct pvr_device`; Linux integer types and bit macros.
- Integration role: lets per-command definition tables describe field offsets, widths, feature gating, extension headers, and final destination struct size.
- Risks: `offset` and `dest_size` are raw byte offsets into firmware structs; mismatches with actual struct layout become silent corruption unless caught elsewhere.
- Study notes: feature gating supports both positive and negative conditions using `PVR_FEATURE_NOT`.
