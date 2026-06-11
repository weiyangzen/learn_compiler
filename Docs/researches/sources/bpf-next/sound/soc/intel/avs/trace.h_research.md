# Research: sources/bpf-next/sound/soc/intel/avs/trace.h

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/trace.h`
- Purpose: declares AVS tracepoints for DSP core operations, IPC headers/payloads, and D0ix decisions.
- Important symbols: `TRACE_EVENT(avs_dsp_core_op)`, shared `DECLARE_EVENT_CLASS(avs_ipc_msg_hdr)`, `TRACE_EVENT_CONDITION(avs_ipc_msg_payload)`, and convenience macros `trace_avs_request/reply/notify`.
- Dependencies: Linux tracepoint infrastructure and `trace_avs_msg_payload()` helper from `trace.c`.
- Integration role: observability surface for IPC traffic and power-state behavior across platform files and message send paths.
- Risks/study notes: payload tracing only fires when `data && size`; macro helpers trace both header and payload, so callers should ensure payload memory remains valid through tracing call sites.
