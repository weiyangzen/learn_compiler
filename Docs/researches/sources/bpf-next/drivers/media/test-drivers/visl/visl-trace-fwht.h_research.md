# Research: sources/bpf-next/drivers/media/test-drivers/visl/visl-trace-fwht.h

Source group: `group-002236-23487267c2c7`
Grouped report: `Docs/researches/groups/group-002236-23487267c2c7_research.md`

## `sources/bpf-next/drivers/media/test-drivers/visl/visl-trace-fwht.h`
- Purpose: FWHT tracepoint definition for `struct v4l2_ctrl_fwht_params`.
- Important symbols/config: `TRACE_SYSTEM visl_fwht_controls`, one event class `v4l2_ctrl_fwht_params_tmpl`, one concrete event `v4l2_ctrl_fwht_params`.
- Dependencies/integration/risk: depends on FWHT control flags and is called from `visl_trace_ctrls()`. Study note: compared with other trace headers, this one is compact and manually enumerates fields instead of copying the whole struct via `__field_struct`.
