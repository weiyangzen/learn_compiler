# Research: sources/bpf-next/drivers/infiniband/hw/cxgb4/cm.c

Source group: `group-001976-db04570b7809`
Grouped report: `Docs/researches/groups/group-001976-db04570b7809_research.md`

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/cm.c`
- Purpose: Chelsio iWARP connection manager. It drives active/passive TCP offload setup, MPA negotiation, endpoint lifetime, timeout handling, and translation between adapter CPL/FW messages and `iw_cm` upcalls.
- Important symbols/configuration: endpoint states in `states[]` / `enum c4iw_ep_state`; module params like `nocong`, `enable_ecn`, `dack_mode`, `c4iw_max_read_depth`, `peer2peer`, `p2p_type`, `ep_timeout_secs`, `mpa_rev`, `markers_enabled`, `crc_enabled`, `rcv_win`, `snd_win`; per-EP refs via `c4iw_get_ep`/`c4iw_put_ep`, `ref_cm_id`/`deref_cm_id`, `ref_qp`/`deref_qp`; work dispatch via `rxq`, `workq`, `sched()`, `process_work()`.
- Dependencies: heavy use of cxgb4 offload helpers (`cxgb4_l2t_send`, `cxgb4_ofld_send`, TID/ATID/STID allocators, CLIP handling), Linux route/neighbour APIs, RDMA CM types (`iw_cm_event`, `iw_cm_id`), and QP state transitions through `c4iw_modify_qp()`.
- Integration role: central glue between TCP/CPL transport events and the higher RDMA endpoint/QP model. `c4iw_handlers[]`/`work_handlers[]` are the ingress table from cxgb4 ULD receive paths; `c4iw_connect`, `c4iw_create_listen`, `c4iw_accept_cr`, `c4iw_reject_cr`, and `c4iw_ep_disconnect` are the main verbs-facing entry points.
- Risks: this file is state-machine heavy and concurrency heavy. Key fragility points are timer/refcount interplay, xarray removal before free, deferred ARP-failure cleanup using fake CPL opcodes, reconnect-on-MPA-v1 fallback, and multi-stage abort/close transitions. The `crc_enabled` expressions in MPA parsing use `((mpa->flags & MPA_CRC) | crc_enabled) ? 1 : 0`, so enabling the module param forces CRC “on” regardless of peer flags.
- Study notes: trace active-open as `c4iw_connect -> send_connect -> act_establish -> send_flowc/send_mpa_req -> process_mpa_reply`; passive-open as `pass_accept_req -> accept_cr -> pass_establish -> process_mpa_request -> c4iw_accept_cr`; teardown centers on `peer_close`, `peer_abort`, `abort_rpl`, `close_con_rpl`, and `process_timeout`.
