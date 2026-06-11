# Research: sources/bpf-next/drivers/staging/media/meson/vdec/vdec_helpers.c

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec_helpers.c`
- Purpose: shared helpers for register access, AM21C compressed-buffer sizing, Meson canvas programming, timestamp bookkeeping, decoded-buffer completion, aspect-ratio calculation, source-change signaling, and fatal-session abort.
- Important symbols/config: `amvdec_read/write_*`, `amvdec_am21c_*`, `amvdec_set_canvases()`, `amvdec_add_ts()/remove_ts()`, `amvdec_dst_buf_done[_offset/_idx]()`, `amvdec_src_change()`, `amvdec_abort()`.
- Dependencies/integration: used by essentially every codec/core file. It bridges hardware buffer indices/offsets back to vb2 buffers and V4L2 events.
- Risks: `allow_drop` parameter in `amvdec_dst_buf_done_offset()` is unused. Canvas allocation has no rollback on partial failure inside `amvdec_set_canvases()`. Timestamp/offset matching is heuristic and can discard old unmatched entries after 32 checks.
- Study notes: `amvdec_src_change()` is central to resolution-change behavior: it either resumes in-place if the capture queue already fits, or flips the session into `STATUS_NEEDS_RESUME` and emits `V4L2_EVENT_SOURCE_CHANGE`.
