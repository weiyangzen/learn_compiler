## `sources/bpf-next/drivers/infiniband/hw/hfi1/rc.c`
- Purpose: core RC transport engine for HFI1. It builds requester packets (`hfi1_make_rc_req`), responder packets (`make_rc_ack`, `hfi1_send_rc_ack`), processes ACK/NAK/read responses (`do_rc_ack`, `rc_rcv_resp`), handles retries/restarts (`reset_psn`, `hfi1_restart_rc`), and consumes incoming RC requests (`hfi1_rc_rcv`).
- Important symbols/state: `find_prev_entry()` walks the responder ACK queue; `qp->s_state` is overloaded with real opcodes plus restart sentinels; `qp->s_ack_state`, `s_tail_ack_queue`, `s_acked_ack_queue`, `s_num_rd_atomic`, `s_last_psn`, `s_sending_psn/hpsn` drive retry/completion ordering; TID RDMA paths are interleaved via `TID_OP(...)`, `tid_rdma_request`, and `pending_tid_*` counters.
- Dependencies: heavy coupling to `rdmavt` QP/SWQE state, HFI1 header builders from `ruc.c`, SDMA txreq plumbing, TID RDMA helpers, retry/RNR timers, MR/SGE lifetime helpers, and tracepoints. Locking is explicit: many paths require `qp->s_lock`, some temporarily drop it and take `r_lock`.
- Integration role: this is the RC datapath bridge between receive interrupt handling and the send engine. It decides when to emit inline ACKs vs queued responses, when to schedule send work, how PSNs advance across retransmit, and how RC semantics coexist with HFI1-specific TID RDMA extensions and congestion signals (`process_becn`).
- Risks/study notes: the file is state-machine dense and restart logic relies on sentinel `s_state` values that do not mean “currently sending that opcode”; ACK queue wrap and MR release rules matter; TID RDMA write/read branches diverge from vanilla RC in several places; `s_rdma_ack_cnt` and `RVT_S_RESP_PENDING` ordering is protected with barriers and is easy to break.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/rc.h`
- Purpose: small RC helper header shared by RC code paths.
- Important symbols: `OP(x)` aliases RC opcode names; `update_ack_queue()` advances both ACK queue tail pointers and resets `s_ack_state`; `rc_defered_ack()` queues a QP on `rcd->qp_wait_list`; `restart_sge()` converts PSN delta to byte offset; `release_rdma_sge_mr()` drops responder MR refs safely.
- Dependencies: `rvt_qp`, `rvt_swqe`, `rvt_ack_entry`, `rvt_restart_sge()`, `rvt_put_mr()`, queue sizing through `rvt_size_atomic()`.
- Integration role: codifies the small invariants that `rc.c` depends on for resend and deferred-ACK handling.
- Risks/study notes: helpers are simple but mutate shared queue state directly; the misspelled `rc_defered_ack` is API surface inside this driver and appears widely used.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/ruc.c`
- Purpose: common RC/UC send/receive utilities. It validates incoming addressing headers (`hfi1_ruc_check_hdr`), builds GRHs (`hfi1_make_grh`), constructs 9B/16B transport headers with optional AHG reuse, and runs the generic send loop (`hfi1_do_send`).
- Important symbols/config: `build_ahg()` manages on-chip header generation reuse for middle packets; `hfi1_make_ruc_header_9B/16B()` insert P_Key, migration/BECN bits, GRH, padding, and AHG mode; `hfi1_schedule_send_yield()` enforces timeslicing; `hfi1_do_send()` selects RC/UC/UD builders and handles loopback fast paths.
- Dependencies: QP address handles and migration state, SDMA engine/AHG APIs, packet/header format helpers, workqueue congestion checks, `get_waiting_verbs_txreq()`, and per-port SL/SC/VL mappings.
- Integration role: `rc.c` relies on this file for the final wire header and for the actual send-engine execution model. AHG optimization is only possible because RC/UC builders signal “middle” packets into these helpers.
- Risks/study notes: AHG is intentionally disabled by GRH, BECN, and non-migrated states; header selection differs between 9B and 16B multicast/global cases; `hfi1_ruc_check_hdr()` is part of path migration correctness and touches `s_lock` only around `hfi1_migrate_qp()`.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/sdma.c`
- Purpose: full Send DMA backend. It initializes engines, programs CSRs, manages descriptor rings, submits/completes `sdma_txreq`s, performs engine/VL/CPU selection, and runs a large state machine for startup, halt, cleanup, freeze, and recovery.
- Important symbols/config: module params `sdma_descq_cnt`, `sdma_idle_cnt`, `mod_num_sdma`, `sdma_desct_intr`; state/event tables (`enum sdma_states/events`, `sdma_action_table`); ring progress/completion via `sdma_make_progress()`, `submit_tx()`, `sdma_send_txreq()`, `sdma_send_txlist()`; mapping control via `sdma_map_init()`, `sdma_select_engine_*()`, and per-CPU affinity RCU hash tables.
- Dependencies: DMA API, CSR accessors, RCU/rhashtable, workqueues/tasklets/timers, `iowait`, tracepoints, and hardware capability bits from `hfi.h`. It also assumes AHG descriptor semantics defined in `sdma.h`.
- Integration role: transport code hands built txreqs here; sysfs later exposes its CPU/VL affinity knobs. Error handling paths feed back into QP wakeups through `iowait` and flush aborted packets when an engine stops running.
- Risks/study notes: correctness depends on head/tail lock discipline plus `seqlock_t`; software/hardware head synchronization has special idle-interrupt handling; non-running submission paths redirect txreqs into a flush list; CPU-affinity maps use mutex + RCU + rhashtable and are easy to reason about only if read as a separate subsystem.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/sdma.h`
- Purpose: exported SDMA API and descriptor/engine definitions used by verbs and other senders.
- Important symbols/config: descriptor bitfields (`SDMA_DESC0_*`, `SDMA_DESC1_*`), AHG constants/modes, `struct sdma_engine`, `struct sdma_vl_map`, and inline builders `sdma_txinit[_ahg]()`, `sdma_txadd_{page,daddr,kvaddr}()`, `sdma_build_ahg_descriptor()`, `sdma_engine_progress_schedule()`.
- Dependencies: `hfi.h`, `verbs.h`, `sdma_txreq.h`, DMA helpers, and engine implementation in `sdma.c`.
- Integration role: this is the contract layer between packet builders and the SDMA engine. Callers construct txreqs fragment-by-fragment here, then hand them to `sdma_send_txreq()`/`sdma_send_txlist()`.
- Risks/study notes: several “public” helpers encode non-obvious invariants: the descriptor generation field temporarily stores mapping type before hardware generation is injected, the last descriptor may be synthetic padding, and callbacks/context-release hooks may run in interrupt context.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/sdma_txreq.h`
- Purpose: defines the per-packet SDMA request object and per-fragment canonical descriptor.
- Important symbols: `struct sdma_desc` stores raw qwords plus optional `pinning_ctx` and `ctx_put`; `struct sdma_txreq` tracks descriptor storage, coalescing buffer, outstanding byte count, callback, and flags; status codes `SDMA_TXREQ_S_*` and flags including `SDMA_TXREQ_F_AHG_COPY`, `SDMA_TXREQ_F_USE_AHG`, `SDMA_TXREQ_F_VIP`.
- Dependencies: list primitives and the inline builder/submit code in `sdma.h`/`sdma.c`.
- Integration role: all higher-level send paths embed or allocate this struct, usually as the first member of a larger transport-specific object.
- Risks/study notes: default inline storage is small (`NUM_DESC == 6`) and relies on extension/coalescing paths for larger packets; `ctx_put` must not sleep; `sdma_txreq_built()` only tests `num_desc`, so partially built txreqs are still “built” by that definition.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/sysfs.c`
- Purpose: sysfs exposure for HFI1 device, per-port congestion-control data, SL/SC/VL mappings, and per-SDMA-engine controls.
- Important symbols/config: binary CC readers `cc_table_bin_read()`/`cc_setting_bin_read()`; per-port groups `CCMgtA`, `sc2vl`, `sl2sc`, `vl2mtu`; device attrs like `hw_rev`, `board_id`, `tempsense`, `chip_reset`; SDMA kobjects with `cpu_list` and `vl` attributes via `hfi1_verbs_register_sysfs()`.
- Dependencies: IB sysfs helpers, RCU-protected congestion state, SDMA sysfs helpers (`sdma_get/set_cpu_to_sde_map`, `sdma_engine_get_vl`), capability checks, and device/port data structures from `hfi.h`.
- Integration role: this is the operational surface for observing driver state and steering SDMA CPU affinity from userspace; it ties directly into the SDMA mapping subsystem in `sdma.c`.
- Risks/study notes: string stores are permissive prefix checks (`"on"`, `"off"`, `"reset"`); binary CC readers trust fixed struct layouts and RCU lifetime; sysfs registration unwinds by `kobject_put()` on failure, so creation order matters when auditing teardown behavior.
