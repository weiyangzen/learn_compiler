# Research: sources/bpf-next/drivers/media/test-drivers/visl/visl-trace-mpeg2.h

Source group: `group-002236-23487267c2c7`
Grouped report: `Docs/researches/groups/group-002236-23487267c2c7_research.md`

## `sources/bpf-next/drivers/media/test-drivers/visl/visl-trace-mpeg2.h`
- Purpose: MPEG-2 tracepoint set for sequence, picture, and quantisation controls.
- Important symbols/config: `TRACE_SYSTEM visl_mpeg2_controls`; event classes `v4l2_ctrl_mpeg2_seq_tmpl`, `v4l2_ctrl_mpeg2_pic_tmpl`, `v4l2_ctrl_mpeg2_quant_tmpl`.
- Dependencies/integration/risk: driven from `visl_trace_ctrls()` for MPEG-2 stateless requests. Study note: picture traces include backward/forward reference timestamps, matching the reference-frame overlay logic in `visl-dec.c`.
