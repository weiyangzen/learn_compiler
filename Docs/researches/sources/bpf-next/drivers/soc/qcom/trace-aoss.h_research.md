# Research: sources/bpf-next/drivers/soc/qcom/trace-aoss.h

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/qcom/trace-aoss.h`
Purpose: Tracepoint definitions for Qualcomm AOSS message send and completion events.

Important symbols/configuration: `TRACE_EVENT(aoss_send)` captures only the message string; `TRACE_EVENT(aoss_send_done)` captures the string and return code. `TRACE_SYSTEM` is `qcom_aoss`, and `TRACE_INCLUDE_FILE` is `trace-aoss`.

Dependencies/integration: Standard Linux ftrace tracepoint generation via `<linux/tracepoint.h>` and `<trace/define_trace.h>`; intended to be included by the AOSS driver implementation.

Risks/study notes: Only string payload and result code are recorded, so higher-level context must come from the caller. Header follows normal multi-read guards.
