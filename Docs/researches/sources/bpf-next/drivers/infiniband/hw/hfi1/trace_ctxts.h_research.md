# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/trace_ctxts.h

Source group: `group-001985-6da968b645f0`
Grouped report: `Docs/researches/groups/group-001985-6da968b645f0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_ctxts.h`
- Purpose: tracepoint definitions for context-level state.
- Important events: `hfi1_uctxtdata` logs runtime receive/PIO context state; `hfi1_ctxt_info` logs static context sizing; `ctxt_rsm_hist` emits the receive-side histogram string built in `trace.c`.
- Dependencies/integration: includes `hfi.h`, uses `DD_DEV_ENTRY/DD_DEV_ASSIGN`, `get_hdrq_cnt()`, and `struct hfi1_ctxt_info`. `trace.c` supplies `hfi1_trace_print_rsm_hist()`.
- Binary/tooling role: defines a stable-ish trace payload schema for context inspection through Linux tracepoints.
- Risks/study notes: these events are diagnostic only, but the payload fields mirror driver-internal context layout closely, so field drift changes observability.
