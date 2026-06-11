# Research: sources/bpf-next/drivers/scsi/libfc/fc_exch.c

Source group: `group-003216-3ea638df0d57`
Grouped report: `Docs/researches/groups/group-003216-3ea638df0d57_research.md`

## `sources/bpf-next/drivers/scsi/libfc/fc_exch.c`
- Purpose: core Fibre Channel exchange/sequence manager for libfc, handling XID allocation, request/response tracking, timeouts, aborts, recovery qualifiers, BLS/ELS control handling, and dispatch of received frames.
- Important symbols: manager structures `fc_exch_mgr`, `fc_exch_pool`, `fc_exch_mgr_anchor`; send/alloc APIs `fc_exch_seq_send()`, `fc_seq_send()`, `fc_seq_start_next()`, `fc_seq_set_resp()`, `fc_exch_done()`; receive path `fc_exch_recv()` and helpers for request/response/BLS routing; reset/admin APIs `fc_exch_mgr_alloc()`, `fc_exch_mgr_add()`, `fc_exch_mgr_reset()`, `fc_exch_mgr_free()`, `fc_setup_exch_mgr()`.
- Dependencies: libfc frame/port APIs, mempools, percpu allocation, ordered workqueue for timeout handling, FC-FS2 control semantics, and higher-level receive callbacks such as `fc_lport_recv()`.
- Integration role: this is the control core beneath ELS/CT, discovery, and FCP traffic. It owns XID space, binds incoming frames to existing exchanges or creates responder exchanges, invokes upper-layer response callbacks, and performs FC-defined abort/REC/RRQ flows.
- Risks: concurrency is complex: pool lock vs exchange lock ordering, response-handler serialization (`resp_active`, `resp_task`, waitqueue), timeout work retaining references, and reset/cleanup racing with callbacks. The quarantine path and per-CPU XID mapping also merit careful study.
- Study notes: XIDs encode CPU in low bits via `fc_cpu_mask`/`fc_cpu_order`; responder exchanges flip originator/responder IDs and move the allocated XID into `rxid`; REC/RRQ support is implemented with `ESB_ST_REC_QUAL`; `fc_exch_recv()` dispatches primarily by `fh_type` and `F_CTL` `EX_CTX`/`SEQ_CTX` bits.
