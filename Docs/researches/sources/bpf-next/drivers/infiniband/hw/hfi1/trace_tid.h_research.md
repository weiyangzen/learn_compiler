# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/trace_tid.h

Source group: `group-001986-ddc6f067156c`
Grouped report: `Docs/researches/groups/group-001986-ddc6f067156c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_tid.h`
- Purpose: defines the `hfi1_tid` tracepoint family for TID RDMA, expected receive TID programming, OPFN negotiation, sender/responder state, flow/page/TID-entry dumps, and error paths.
- Important symbols: `tidtype_name/show_tidtype`, many shared `*_PRN` format macros, helper declarations `hfi1_trace_get_tid_ctrl/len/idx()`, and a large set of `DECLARE_EVENT_CLASS` templates reused by `DEFINE_EVENT` instances.
- Dependencies: Linux tracepoint machinery plus HFI1/RDMA-private types from `hfi.h` such as `struct rvt_qp`, `struct hfi1_qp_priv`, `struct tid_rdma_flow`, `struct tid_rdma_request`, `DD_DEV_ENTRY`, and `dd_from_ibdev()`.
- Integration role: this is observability infrastructure only; runtime TID RDMA and expected-receive code can emit stable structured diagnostics without duplicating formatting logic.
- Risks/study notes: several events directly expose internal state-machine fields, so field/layout drift in `hfi1_qp_priv` or TID structs will silently desync traces. `hfi1_responder_info_template` declares `r_nak_state` but does not assign or print it, which looks like stale or incomplete instrumentation.
