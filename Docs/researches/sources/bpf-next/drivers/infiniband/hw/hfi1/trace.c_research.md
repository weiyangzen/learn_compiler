# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/trace.c

Source group: `group-001985-6da968b645f0`
Grouped report: `Docs/researches/groups/group-001985-6da968b645f0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace.c`
- Purpose: implementation for packet/trace formatting helpers and trace-level wrapper functions. It converts IB/OPA/TID RDMA headers into human-readable trace output.
- Important symbols: `__get_ib_hdr_len`, `__get_16b_hdr_len`, `hfi1_trace_packet_hdr_len`, `hfi1_trace_fmt_lrh`, `hfi1_trace_fmt_rest`, and especially `parse_everbs_hdrs()`, which formats standard RC/UC/UD plus TID RDMA opcodes (`WRITE_REQ/RESP/DATA`, `READ_REQ/RESP`, `ACK`, `RESYNC`).
- Dependencies/integration: depends on `trace.h`, `exp_rcv.h`, `ipoib.h`, header layout helpers/macros like `KDETH_GET`, `EXP_TID_GET`, `ib_bth_get_*`, and symbolic opcode tables declared in trace headers. The `__hfi1_trace_fn(...)` expansions here back the debug macros from `trace_dbg.h`.
- Trace ABI role: the strings and field ordering here determine what ftrace/perf users see for TID RDMA packets and debug channels; `hfi1_trace_print_rsm_hist()` also exposes a static histogram view via tracepoints.
- Risks/study notes: formatting code must stay aligned with wire/header struct definitions and opcode tables; drift here will mislead debugging without breaking compile. `parse_everbs_hdrs()` is the best place to study the expected visible shape of each TID RDMA packet type.
