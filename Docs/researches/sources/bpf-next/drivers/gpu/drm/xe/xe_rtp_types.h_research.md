# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_rtp_types.h

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_rtp_types.h`
- Purpose: RTP core structs/enums.
- Important symbols: `struct xe_rtp_action`, `struct xe_rtp_rule`, `struct xe_rtp_entry_sr`, `struct xe_rtp_entry`, and `struct xe_rtp_process_ctx`.
- Integration role: schema used by the macro DSL and processor.
- Risks/study notes: `u8` fields keep tables compact but imply fixed enum/value ranges.
