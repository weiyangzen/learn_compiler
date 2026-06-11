# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/opfn.c

Source group: `group-001982-b45305ce3a06`
Grouped report: `Docs/researches/groups/group-001982-b45305ce3a06_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/opfn.c`
- Purpose: implements OPFN, an Omni-Path RC-QP feature negotiation mechanism, currently wired for TID RDMA negotiation.
- Important symbols:
  - `struct hfi1_opfn_type` defines per-feature hooks for request/response/reply/error handling.
  - `hfi1_opfn_handlers[]` currently only registers `STL_VERBS_EXTD_TID_RDMA`.
  - `opfn_conn_request()` builds and posts an `IB_WR_OPFN` compare-swap against `HFI1_VERBS_E_ATOMIC_VADDR`, encoding the capability code in the low nibble.
  - `opfn_conn_response()` handles incoming OPFN requests and writes response data into `rvt_ack_entry::atomic_data`.
  - `opfn_conn_reply()` finalizes an outstanding negotiation and marks capabilities completed.
  - `opfn_conn_error()` clears all negotiated/in-progress features on QP error.
  - `opfn_qp_init()` seeds OPFN request bits when RC QPs transition to RTS with supported PMTU/capability conditions.
  - `opfn_trigger_conn_request()` notices peer support via BTH1 extended bit and starts negotiation.
  - `opfn_init()/exit()` own the dedicated high-priority per-CPU workqueue.
- Dependencies: QP private state from `hfi.h`/`qp.h`, TID RDMA handlers from elsewhere, workqueues, tracing, and the verbs send path.
- Integration role: feature-negotiation side channel layered on top of RC atomic operations; lets both peers converge on optional HFI1 behavior without ULP involvement.
- Risks:
  - Only one OPFN request may be in progress (`priv->opfn.curr`); lost replies or unexpected errors rely on retry/reschedule behavior.
  - Low-nibble capability encoding and bitmask math must stay aligned with `enum hfi1_opfn_codes`.
  - Error handling aggressively clears negotiated features when QP enters error state.
- Study notes: follow the state machine fields in `priv->opfn`: `extended`, `requested`, `completed`, `curr`. That is the real protocol state.
