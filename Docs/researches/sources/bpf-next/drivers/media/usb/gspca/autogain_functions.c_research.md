# Research: sources/bpf-next/drivers/media/usb/gspca/autogain_functions.c

Source group: `group-002255-e4c96053ecee`
Grouped report: `Docs/researches/groups/group-002255-e4c96053ecee_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/autogain_functions.c`
- Purpose: shared exported auto-gain/auto-exposure helpers for GSPCA drivers.
- Important symbols: `gspca_expo_autogain()` implements a knee-based algorithm; `gspca_coarse_grained_expo_autogain()` is tailored for devices whose exposure control changes in large steps.
- Dependencies: both consume generic `struct gspca_dev` V4L2 controls (`autogain`, `gain`, `exposure`) and mutate them via `v4l2_ctrl_s_ctrl()`. Debug goes through `gspca_dbg()`.
- Integration role: drivers can call these from frame-processing paths instead of reimplementing exposure heuristics; both are exported with `EXPORT_SYMBOL`.
- Risks/study notes: the helpers assume control ranges/defaults are meaningful and stable. The coarse-grained variant carries internal hysteresis in `gspca_dev->exp_too_low_cnt/high_cnt`, so callers must preserve that state frame to frame.
