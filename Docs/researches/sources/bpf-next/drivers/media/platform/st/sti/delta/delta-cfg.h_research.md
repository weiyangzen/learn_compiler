# Research: sources/bpf-next/drivers/media/platform/st/sti/delta/delta-cfg.h

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-cfg.h`
- Purpose: global DELTA decoder configuration constants.
- Important symbols: firmware version string `DELTA_FW_VERSION`, min/max dimensions, 32x32 frame alignment, default stream/frame formats, `DELTA_MAX_FRAMES`, autosuspend delay, and decoder registry cap `DELTA_MAX_DECODERS`.
- Dependencies: uses V4L2 fourccs and `VIDEO_MAX_FRAME`; conditionally declares `mjpegdec`.
- Integration role: shared policy layer consumed by `delta.h`, `delta-v4l2.c`, and codec code.
- Risks: `DELTA_MAX_FRAMES` derives from heuristics and then clamps to `VIDEO_MAX_FRAME`; changing one constant affects queue sizing and decoder buffer pressure.
- Study notes: alignment and frame-count macros directly shape vb2 negotiation and buffer lifecycle behavior.
