# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_trace.h

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_trace.h`
- Purpose: defines tracepoints for PM events, job lifecycle, and JSM message traffic.
- Important symbols: `TRACE_EVENT(pm)`, `TRACE_EVENT(job)`, and `TRACE_EVENT(jsm)`; the JSM tracepoint converts enum message type through `ivpu_jsm_msg_type_to_str()`.
- Dependencies: requires `ivpu_job.h`, `ivpu_jsm_msg.h`, `ivpu_ipc.h`, and Linux tracepoint infrastructure.
- Integration role: common debugging/telemetry layer consumed throughout the IVPU driver via `trace_pm`, `trace_job`, and presumably `trace_jsm`.
- Risks: tracepoint field extraction dereferences live job/message structs, so call sites must pass valid objects.
- Study notes: `TRACE_INCLUDE_FILE ivpu_trace` plus `define_trace.h` pattern indicates standard split declaration/instantiation arrangement.
