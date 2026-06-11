## `sources/bpf-next/drivers/infiniband/hw/cxgb4/cm.c`
- Purpose: Chelsio iWARP connection manager. It drives active/passive TCP offload setup, MPA negotiation, endpoint lifetime, timeout handling, and translation between adapter CPL/FW messages and `iw_cm` upcalls.
- Important symbols/configuration: endpoint states in `states[]` / `enum c4iw_ep_state`; module params like `nocong`, `enable_ecn`, `dack_mode`, `c4iw_max_read_depth`, `peer2peer`, `p2p_type`, `ep_timeout_secs`, `mpa_rev`, `markers_enabled`, `crc_enabled`, `rcv_win`, `snd_win`; per-EP refs via `c4iw_get_ep`/`c4iw_put_ep`, `ref_cm_id`/`deref_cm_id`, `ref_qp`/`deref_qp`; work dispatch via `rxq`, `workq`, `sched()`, `process_work()`.
- Dependencies: heavy use of cxgb4 offload helpers (`cxgb4_l2t_send`, `cxgb4_ofld_send`, TID/ATID/STID allocators, CLIP handling), Linux route/neighbour APIs, RDMA CM types (`iw_cm_event`, `iw_cm_id`), and QP state transitions through `c4iw_modify_qp()`.
- Integration role: central glue between TCP/CPL transport events and the higher RDMA endpoint/QP model. `c4iw_handlers[]`/`work_handlers[]` are the ingress table from cxgb4 ULD receive paths; `c4iw_connect`, `c4iw_create_listen`, `c4iw_accept_cr`, `c4iw_reject_cr`, and `c4iw_ep_disconnect` are the main verbs-facing entry points.
- Risks: this file is state-machine heavy and concurrency heavy. Key fragility points are timer/refcount interplay, xarray removal before free, deferred ARP-failure cleanup using fake CPL opcodes, reconnect-on-MPA-v1 fallback, and multi-stage abort/close transitions. The `crc_enabled` expressions in MPA parsing use `((mpa->flags & MPA_CRC) | crc_enabled) ? 1 : 0`, so enabling the module param forces CRC “on” regardless of peer flags.
- Study notes: trace active-open as `c4iw_connect -> send_connect -> act_establish -> send_flowc/send_mpa_req -> process_mpa_reply`; passive-open as `pass_accept_req -> accept_cr -> pass_establish -> process_mpa_request -> c4iw_accept_cr`; teardown centers on `peer_close`, `peer_abort`, `abort_rpl`, `close_con_rpl`, and `process_timeout`.

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/cq.c`
- Purpose: completion queue implementation for cxgb4 iWARP. It creates/destroys HW CQs, polls CQEs, translates adapter CQEs into `ib_wc`, and synthesizes software CQEs for flush/error paths.
- Important symbols/configuration: `create_cq()`/`destroy_cq()`, `poll_cq()`/`c4iw_poll_cq()`, `c4iw_flush_hw_cq()`, `c4iw_flush_sq()`, `c4iw_flush_rq()`, `insert_sq_cqe()`, `insert_recv_cqe()`, and SRQ helpers `reap_srq_cqe()` / `post_pending_srq_wrs()`. User CQs may use 32-byte CQEs via `ucontext->is_32b_cqe`.
- Dependencies: firmware resource WRs (`fw_ri_res_wr`), DMA-coherent CQ memory, T4 queue helpers from `t4.h`, xarray CQ registration in `rhp->cqs`, and QP/SRQ state under `qhp->lock`/`srq->lock`.
- Integration role: sits between low-level CQ ring formats and RDMA core completion semantics. It also supports async cleanup flows from CM/QP teardown by converting flushed or out-of-order hardware completions into software-visible CQEs.
- Risks: correctness depends on subtle ordering rules for unsignaled WRs, READ response translation, and out-of-order completion buffering in `sw_sq`. Lock hierarchy matters: CQ lock before QP lock, and optionally SRQ lock. Mis-handling `oldest_read` or `flush_cidx` would corrupt completion accounting.
- Study notes: read `poll_cq()` carefully; it is the main semantic bridge. READ completions are rewritten from `FW_RI_READ_RESP` into synthetic `FW_RI_READ_REQ`-style send completions, and error CQEs set WQ error state which later changes WC status mapping.

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/device.c`
- Purpose: module/device lifecycle and cxgb4 ULD integration. It allocates the RDMA device, initializes resource pools, wires receive/control/state-change callbacks, exposes debugfs, and handles doorbell flow-control recovery.
- Important symbols/configuration: module params `allow_db_fc_on_t5`, `allow_db_coalescing_on_t5`, `c4iw_wr_log`, `c4iw_wr_log_size_order`; ULD registration block `c4iw_uld_info`; lifecycle functions `c4iw_alloc`, `c4iw_dealloc`, `c4iw_rdev_open`, `c4iw_rdev_close`, `c4iw_uld_state_change`; debugfs helpers `setup_debugfs`, `wr_log_show`, `stats_show`, `qp_open`, `ep_open`, `stag_open`.
- Dependencies: cxgb4 ULD API (`cxgb4_register_uld`, `rx_handler`, `state_change`, `control`), BAR2/OCQ MMIO mapping, xarrays for QPs/CQs/MRs/endpoint IDs, and RDMA device registration work (`reg_workq`, `c4iw_register_device`).
- Integration role: top-level adapter binding layer. `c4iw_uld_rx_handler()` receives CPL/FW traffic from the NIC and dispatches into `c4iw_handlers[]`; `c4iw_uld_control()` handles doorbell-full/empty/drop notifications and coordinates queue stop/resume/recovery.
- Risks: doorbell recovery is complex and cross-cuts all QPs. `stop_queues()`, `resume_queues()`, and `recover_queues()` manipulate shared state under xarray locks plus per-QP locks; failure in `cxgb4_sync_txq_pidx()` is treated as fatal. Debugfs dump code explicitly admits races because it snapshots mutable objects without stable pinning.
- Study notes: this file is the best entry point for overall architecture. Follow `c4iw_uld_state_change(CXGB4_STATE_UP)` to see creation order, then `c4iw_uld_rx_handler()` to see how incoming CPL/FW traffic reaches CM/CQ/event code.

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/ev.c`
- Purpose: asynchronous event handling for CQE-based errors and CQ notifications. It converts adapter async/error CQEs into `ib_event`s for QPs and CQs.
- Important symbols/configuration: `c4iw_ev_dispatch()` for CQE error routing, `post_qp_event()` for event generation and optional QP transition to `C4IW_QP_STATE_TERMINATE`, and `c4iw_ev_handler()` for normal CQ notification by queue id.
- Dependencies: CQE field macros from `t4.h`, xarray lookups for QPs/CQs, QP refcount and CQ refcount helpers, and `c4iw_modify_qp()` for protocol-driven terminate transitions.
- Integration role: invoked from deferred FW6 message handling (`FW6_TYPE_CQE`) and from adapter notification queue processing. It is the async-error side of the completion path, complementing `cq.c` polling.
- Risks: error reporting depends on successful QP/CQ lookup from IDs embedded in the CQE. Lost or stale IDs degrade to logging only. The dispatch path also mixes event generation with protocol action, e.g. pushing RTS QPs to TERMINATE before notifying the upper layer.
- Study notes: useful map from Chelsio CQE statuses to InfiniBand events lives in the `switch (CQE_STATUS(err_cqe))`. `dump_err_cqe()` plus `print_tpte()` are valuable for diagnosing bad STAG/access failures.

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/id_table.c`
- Purpose: simple bitmap-backed ID allocator used for hardware/resource ID spaces.
- Important symbols/configuration: `struct c4iw_id_table`, `c4iw_id_alloc()`, `c4iw_id_free()`, `c4iw_id_table_alloc()`, flags `C4IW_ID_TABLE_F_RANDOM` and `C4IW_ID_TABLE_F_EMPTY`, and `RANDOM_SKIP`.
- Dependencies: Linux bitmap APIs and randomness helpers (`get_random_u32_below`).
- Integration role: foundational utility used by higher-level resource managers for TPT/QID/PDID/SRQ tables declared in `iw_cxgb4.h`.
- Risks: failure sentinel is returned as `u32` value `-1`, so callers must test appropriately. The “random” mode is only pseudo-randomized allocation with a moving search hint; it is not strong unpredictability and does not prevent eventual reuse.
- Study notes: the allocator reserves a prefix unless `C4IW_ID_TABLE_F_EMPTY` is set. `start` is a logical base added on allocation and subtracted on free, so external IDs need not be zero-based.

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/iw_cxgb4.h`
- Purpose: central driver header defining public/internal types, state enums, inline helpers, ABI hooks, and function prototypes for the cxgb4 RDMA implementation.
- Important symbols/configuration: core objects `c4iw_dev`, `c4iw_rdev`, `c4iw_qp`, `c4iw_cq`, `c4iw_mr`, `c4iw_ep`, `c4iw_listen_ep`, `c4iw_ucontext`; CM state/flag/history enums; MPA constants and wire structs; `c4iw_wr_wait`; resource tables; queue-doorbell/mmap helpers; `c4iw_max_read_depth` and `cur_max_read_depth()`.
- Dependencies: Linux core primitives, RDMA core headers, cxgb4/cxgb4_uld/l2t/t4 hardware headers, and userspace ABI header `<rdma/cxgb4-abi.h>`.
- Integration role: defines the shared contract across CM, CQ, memory, QP, event, and device code. Many files depend on its inline helpers for refcounting, wait/wakeup, queue lookups, mmap bookkeeping, and state translation.
- Risks: macros like `c4iw_put_ep`, `c4iw_get_ep`, and wait/ref helpers assume valid object lifetime and nonzero krefs; misuse will turn into hard-to-debug teardown bugs. The header tightly couples software objects to Chelsio hardware formats, so structural changes propagate widely.
- Study notes: treat this as the schema for the subsystem. `struct c4iw_ep` explains most CM fields; `struct c4iw_qp_attributes` explains what `c4iw_modify_qp()` callers are trying to control; mmap helpers clarify userspace CQ/QP BAR exposure.

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/mem.c`
- Purpose: memory registration layer for MRs/MWs/TPT/PBL programming. It allocates STAGs, writes page lists into adapter memory, programs TPT entries, and implements kernel/user MR registration and deregistration.
- Important symbols/configuration: module params `use_dsgl` and `inline_threshold`; write paths `_c4iw_write_mem_inline()`, `_c4iw_write_mem_dma_aligned()`, `_c4iw_write_mem_dma()`, `write_adapter_mem()`; TPT/PBL helpers `write_tpt_entry()`, `write_pbl()`, `allocate_stag()`, `register_mem()`, `dereg_mem()`; verbs entry points `c4iw_get_dma_mr()`, `c4iw_reg_user_mr()`, `c4iw_alloc_mr()`, `c4iw_map_mr_sg()`, `c4iw_dereg_mr()`.
- Dependencies: ULPTX memory-write WR formats, DMA mapping APIs, `ib_umem`/DMA-block iterators, resource pools (`c4iw_pblpool_alloc/free`, TPT table), and firmware completion waiting through `c4iw_wr_wait`.
- Integration role: turns RDMA core MR requests into Chelsio adapter-resident translation structures. Registered MRs are inserted into `rhp->mrs` and later referenced by CQE/error handling and invalidate paths.
- Risks: hardware-specific limits matter; `mr_exceeds_hw_limits()` rejects large MRs on T4/T5. Registration is multi-stage, so failures must unwind PBL allocation, TPT programming, DMA memory, and xarray insertion. DMA-write path falls back to inline on mapping failure, which preserves function but changes performance behavior.
- Study notes: follow user MR registration as `ib_umem_get -> alloc_pbl -> write_pbl -> write_tpt_entry -> finish_mem_reg`. `c4iw_invalidate_mr()` only marks software state invalid in the xarray object; actual STAG teardown still goes through deregistration.
