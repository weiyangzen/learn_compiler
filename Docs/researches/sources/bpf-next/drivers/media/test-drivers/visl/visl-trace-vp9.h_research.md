# Research: sources/bpf-next/drivers/media/test-drivers/visl/visl-trace-vp9.h

Source group: `group-002236-23487267c2c7`
Grouped report: `Docs/researches/groups/group-002236-23487267c2c7_research.md`

## `sources/bpf-next/drivers/media/test-drivers/visl/visl-trace-vp9.h`
- Purpose: VP9 tracepoint set for frame params, compressed header/coefficient state, and motion-vector probabilities.
- Important symbols/config: `TRACE_SYSTEM visl_vp9_controls`; events `v4l2_ctrl_vp9_frame`, `v4l2_ctrl_vp9_compressed_hdr`, `v4l2_ctrl_vp9_compressed_coeff`, `v4l2_vp9_mv_probs`.
- Dependencies/integration/risk: wired into `visl_trace_ctrls()` with one frame causing several trace emissions. Risk is especially high trace verbosity due to multiple large probability tables and coefficient dumps.
