# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-common.h

Source group: `group-002238-efd4c5540893`
Grouped report: `Docs/researches/groups/group-002238-efd4c5540893_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-common.h`
- Purpose: declarations for vivid shared video helpers.
- Important symbols: `fmtfunc` callback type, `fmt_sp2mp[_func]`, `vivid_dv_timings_cap`, format/routing helpers, source-change emitters, selection adjustment, and shared IOCTL handlers (`vidioc_g_std`, `vidioc_g_dv_timings`, `vidioc_g_edid`, etc.).
- Dependencies: relies on vivid-specific structs plus V4L2 core types.
- Integration role: common interface consumed by both capture and output code.
- Risks: broad header surface means subtle behavior is spread across files; call sites need to know whether helpers are RX/TX sensitive (`video_devdata(file)->vfl_dir` checks in the implementation).
- Study notes: useful map of which operations are intentionally shared versus direction-specific.
