# Research: sources/bpf-next/drivers/media/test-drivers/visl/visl-dec.c

Source group: `group-002236-23487267c2c7`
Grouped report: `Docs/researches/groups/group-002236-23487267c2c7_research.md`

## `sources/bpf-next/drivers/media/test-drivers/visl/visl-dec.c`
- Purpose: fake “decode” execution path. It reads stateless controls from the request/context, renders diagnostic text with the V4L2 test-pattern generator, emits tracepoints, optionally dumps bitstreams, sleeps to simulate work, then completes the mem2mem job.
- Important symbols/config: `visl_get_ref_frames`, `visl_tpg_fill`, `visl_trace_ctrls`, `visl_device_run`; AV1 ref-index macros; global behavior knobs `tpg_verbose`, `visl_transtime_ms`, `bitstream_trace_frame_start`, `bitstream_trace_nframes`.
- Dependencies/integration/risk: depends on `visl-dec.h` run-struct layout, trace headers, media requests, vb2 queue lookups, and TPG rendering. Visible risks: `visl_tpg_fill_sequence()` has suspicious field-label logic for `V4L2_FIELD_ALTERNATE`, and `visl_fill_bytesused()` rewrites from the same buffer start each iteration, so verbose multi-plane queue text likely does not accumulate correctly.
