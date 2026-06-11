# Research: sources/bpf-next/drivers/media/test-drivers/visl/visl-trace-h264.h

Source group: `group-002236-23487267c2c7`
Grouped report: `Docs/researches/groups/group-002236-23487267c2c7_research.md`

## `sources/bpf-next/drivers/media/test-drivers/visl/visl-trace-h264.h`
- Purpose: H.264 tracepoint set covering SPS, PPS, scaling matrices, pred weights, slice params, ref-pic lists, decode params, and DPB entries.
- Important symbols/config: `TRACE_SYSTEM visl_h264_controls`; reusable templates for each control/entry type; concrete events like `v4l2_ctrl_h264_sps`, `v4l2_h264_ref_pic_list0`, `v4l2_h264_dpb_entry`.
- Dependencies/integration/risk: used heavily by `visl_trace_ctrls()` when codec is H.264. Risk is that this traces both top-level controls and per-entry arrays, so one frame can expand into many trace records.
