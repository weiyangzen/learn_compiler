# Research: sources/bpf-next/include/rdma/rdmavt_qp.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/rdma/rdmavt_qp.h`
- Purpose: core rdmavt queue-pair header defining QP/RQ/SRQ/SWQE/Ack data structures, send/receive state flags, QPN allocation metadata, and many inline helpers used by RDMA transport drivers.
- Important symbols: `struct rvt_qp` is the central state machine object; `struct rvt_swqe` and `struct rvt_krwq`/`struct rvt_rq` model variable-sized send/receive rings; `RVT_S_*`, `RVT_R_*`, and QP state flags encode transport progress, retry, wait, and flush conditions; `RVT_KDETH_*` and `RVT_AIP_*` define special QPN ranges for packet format interpretation.
- Dependencies/integration: built on `ib_verbs`, `rdma_vt`, `rdmavt_cq`, `rvt-abi`, and kernel timer/RCU/locking primitives; inline CQ helpers route completions through `rvt_cq_enter`; lookup helpers rely on `rvt_dev_info`, `rvt_ibport`, and hashed/RCU-protected QP tables.
- Risks: many fields are concurrency-sensitive and explicitly tied to lock order (`r_rq.lock` before `s_lock`) and memory-ordering (`smp_store_release`, `smp_mb__after_atomic`); `struct rvt_swqe` and receive WQE access depend on manual size arithmetic; UD work request layout is order-dependent (`wr` must be first).
- Study notes: focus on `rvt_qp_complete_swqe()`, `rvt_lookup_qpn()`, credit handling (`rvt_rc_credit_avail()`), timer helpers, and the send/receive ring indices (`s_head/s_tail/s_last`, `r_psn/r_ack_psn`) to understand the transport state machine.
