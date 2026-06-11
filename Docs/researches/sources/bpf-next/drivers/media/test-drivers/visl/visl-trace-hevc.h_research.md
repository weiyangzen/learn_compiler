# Research: sources/bpf-next/drivers/media/test-drivers/visl/visl-trace-hevc.h

Source group: `group-002236-23487267c2c7`
Grouped report: `Docs/researches/groups/group-002236-23487267c2c7_research.md`

## `sources/bpf-next/drivers/media/test-drivers/visl/visl-trace-hevc.h`
- Purpose: HEVC tracepoint set for SPS/PPS/slice/scaling/decode params, pred-weight tables, extended LT/ST RPS controls, and DPB entries.
- Important symbols/config: `TRACE_SYSTEM visl_hevc_controls`; events such as `v4l2_ctrl_hevc_ext_sps_lt_rps`, `v4l2_ctrl_hevc_ext_sps_st_rps`, `v4l2_hevc_dpb_entry`.
- Dependencies/integration/risk: paired with `visl_hevc_ctrls` in core code and invoked from `visl_trace_ctrls()`. Study note: this header covers newer extended HEVC controls too, so it is important for uAPI evolution/testing, not just baseline decode parameters.
