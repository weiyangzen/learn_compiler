# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-touch-cap.c

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-touch-cap.c`
Implements touch capture queue ops and touch-specific ioctls for format, input, and stream parameters, plus the synthetic touch/pressure generator. `vivid_fillbuff_tch()` produces a 21x12 `V4L2_TCH_FMT_DELTA_TD16` frame with baseline noise and sequence-driven gesture patterns (single/double/triple tap, left-to-right move, zoom in/out, palm press, 4x4 multi-press), using `tch_pat_random` to keep each gesture instance deterministic across its short sequence. Dependencies are the touch thread helper, VB2, and common format-conversion helpers. Risk/study point: touch semantics depend directly on frame cadence (`TCH_SEQ_COUNT`, `TCH_PATTERN_COUNT`), so scheduler/resync issues alter the apparent gesture stream.
