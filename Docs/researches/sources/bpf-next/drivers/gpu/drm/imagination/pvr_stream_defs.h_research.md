# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_stream_defs.h

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_stream_defs.h`
- Purpose: extern declarations for the stream-definition tables.
- Important symbols: extern `struct pvr_stream_cmd_defs` objects for geom/frag/compute/transfer/static render/static compute.
- Dependencies: `pvr_stream.h`.
- Integration role: consumers can choose the correct schema object at submission time without depending on the `.c` file internals.
- Risks: none beyond keeping declarations synchronized with definitions.
- Study notes: this header is intentionally thin; the real ABI content lives in `pvr_stream_defs.c`.
