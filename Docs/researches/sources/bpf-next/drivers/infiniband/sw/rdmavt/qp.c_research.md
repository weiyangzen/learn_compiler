# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/qp.c

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/qp.c`
- Purpose: core rdmavt queue-pair implementation. It owns QP number allocation, QP lifecycle, send/recv posting, RC timers, loopback execution, receive-queue allocation, error/reset flows, and the adaptive working-set heuristic for SGE copies.
- Important symbols: `ib_rvt_state_ops` encodes allowed operations per IB QP state; `rvt_create_qp()/rvt_modify_qp()/rvt_destroy_qp()/rvt_query_qp()` are the verbs entry points; `alloc_qpn()/rvt_free_qpn()` manage bitmap-based QPN allocation; `_rvt_reset_qp()/rvt_error_qp()` are the main teardown/error transitions; `rvt_post_send()/rvt_post_recv()/rvt_post_srq_recv()` implement WR enqueue; `rvt_ruc_loopback()` executes same-device RC/UC traffic without the wire.
- Dependencies: heavily uses driver callbacks in `rdi->driver_f` for device-specific send scheduling, quiesce/reset, PMTU translation, private-QP allocation, and retry restart; depends on RDMA core types/helpers, RCU, timers, mmap helpers, MR reference helpers, CQ helpers, and tracepoints.
- Integration role: this is the transport-neutral verbs layer shared by software and hardware drivers using rdmavt. `vt.c` wires these functions into `ib_device_ops`; `rc.c` adds RC credit/AETH helpers; `srq.c` shares receive-queue machinery; trace headers instrument send/completion/timer paths.
- Risks: concurrency is the dominant complexity. Lock ordering across `r_lock`, `s_hlock`, `s_lock`, RCU table membership, timer callbacks, and user-mapped queue state must stay consistent. `rvt_cast_sge()` documents an ABI/layout dependency on internal structs matching `struct ib_sge`. The WSS cleaner is intentionally approximate and atomic-only.
- Study notes: follow lifecycle in this order: `rvt_driver_qp_init()` -> `rvt_create_qp()` -> `rvt_modify_qp(RESET->INIT->RTR/RTS)` -> `rvt_post_send/recv()` -> completion/error/reset -> `rvt_destroy_qp()`. For data movement, pair `rvt_post_one_wr()` with `rvt_send_complete()` and `rvt_copy_sge()`.
