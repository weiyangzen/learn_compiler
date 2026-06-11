## `sources/bpf-next/net/rds/ib_rdma.c`
- Purpose: IB transport memory-region lifecycle and device/IP association; manages MR pools, ODP MRs, connection-to-device attachment, and pool-wide flushing via `rds_ib_mr_wq`.
- Important symbols: `rds_ib_get_device`/`rds_ib_update_ipaddr` use RCU + refcounts over `rds_ib_devices`; `rds_ib_get_mr` selects pooled FRMR vs ODP (`ODP_ZEROBASED`/`ODP_VIRTUAL`); `rds_ib_flush_mr_pool`, `rds_ib_try_reuse_ibmr`, `rds_ib_free_mr` implement dirty/free/clean MR queues and delayed flush.
- Dependencies/integration/risks: depends on `ib_mr.h`, `rds_single_path.h`, IB DMA APIs, and transport callbacks in `rds.h`; feeds generic RDMA APIs via `get_mr`/`sync_mr`/`free_mr`; risk areas are refcount/RCU correctness, freeing in interrupt context, and page dirtying/unpin accounting during teardown.

## `sources/bpf-next/net/rds/ib_recv.c`
- Purpose: receive-ring setup, posted-buffer refill, ACK-only frame handling, fragment reassembly, and congestion bitmap receive for the IB transport.
- Important symbols: `rds_ib_recv_refill` posts `ib_post_recv` entries from `i_recv_ring`; `rds_ib_process_recv` validates header checksum, updates ACK/credit state, builds `rds_ib_incoming` from `r_frag` chains, and dispatches via `rds_recv_incoming`; `rds_ib_set_ack`/`rds_ib_attempt_ack`/`rds_ib_send_ack` implement deferred and piggyback ACK semantics.
- Dependencies/integration/risks: depends on ring helpers in `ib_ring.c`, generic receive path in `recv.c`, page fragments from `page.c`, and send credits from `ib_send.c`; per-CPU refill caches reduce allocation pressure; risks are refill races, frag/header mismatch forcing reconnects, and subtle ordering between ACK flags, credits, and CQ-driven refill.

## `sources/bpf-next/net/rds/ib_ring.c`
- Purpose: generic bounded work-ring accounting for IB send/recv queues using monotonic alloc/free counters.
- Important symbols: `rds_ib_ring_alloc`, `rds_ib_ring_free`, `rds_ib_ring_unalloc`, `rds_ib_ring_completed`; `rds_ib_ring_empty_wait` is the shutdown waitqueue for fully drained rings.
- Dependencies/integration/risks: used by both `ib_send.c` and `ib_recv.c`; assumes allocation is externally serialized while frees happen from interrupt context; note `rds_ib_ring_low()` checks used entries `<= w_nr/2`, so “low” means many free slots, appropriate for refill triggers but easy to misread.

## `sources/bpf-next/net/rds/ib_send.c`
- Purpose: IB transport transmit path for normal SEND frames, RDMA READ/WRITE WRs, and atomic WRs, plus completion-side unmapping and credit handling.
- Important symbols: `rds_ib_xmit` fragments an `rds_message` into SEND WRs, adds extension headers/ACK/credits, and maps SGs once per message; `rds_ib_xmit_rdma` and `rds_ib_xmit_atomic` build specialized WR chains; `rds_ib_send_cqe_handler` walks completed ring entries and releases message ownership.
- Dependencies/integration/risks: tightly coupled to `message.c`, `rdma.c`, `ib_ring.c`, and header flags in `rds.h`; uses `i_credits` atomic packing for send credits and advertised posted credits; risks include partial ring/credit rollback, ownership handoff via `m_final_op`, and signal suppression bugs causing stalled completions.

## `sources/bpf-next/net/rds/ib_stats.c`
- Purpose: per-CPU statistics storage and export for IB transport counters.
- Important symbols: `DEFINE_PER_CPU_SHARED_ALIGNED(struct rds_ib_statistics, rds_ib_stats)`, `rds_ib_stat_names[]`, `rds_ib_stats_info_copy`.
- Dependencies/integration/risks: consumed through generic info reporting (`rds_stats_info_copy`); ordering of `rds_ib_stat_names` must match the `struct rds_ib_statistics` layout from `ib.h`, so ABI-like drift here would silently mislabel counters.

## `sources/bpf-next/net/rds/ib_sysctl.c`
- Purpose: runtime tunables for IB queue sizes, unsignaled WR batching, receive allocation cap, and legacy flow-control switch.
- Important symbols: `rds_ib_sysctl_max_send_wr`, `rds_ib_sysctl_max_recv_wr`, `rds_ib_sysctl_max_unsig_wrs`, `rds_ib_sysctl_max_recv_allocation`, `rds_ib_sysctl_flow_control`; registered under `net/rds/ib`.
- Dependencies/integration/risks: used by send/recv initialization and throttling paths; comment explicitly says `flow_control` sysctl currently does nothing for compatibility, which is a likely operator trap.

## `sources/bpf-next/net/rds/info.c`
- Purpose: fixed-record `getsockopt` snapshot framework for RDS information sources, with pinned user pages and an iterator abstraction.
- Important symbols: `rds_info_register_func`/`rds_info_deregister_func` maintain an optname-to-callback table; `rds_info_copy` writes across pinned user pages with `kmap_atomic`; `rds_info_getsockopt` validates user buffer, pins pages, invokes a registered producer, and returns either element size or `-ENOSPC`.
- Dependencies/integration/risks: shared infrastructure for transport/core stats and info dumps; relies on callbacks filling `struct rds_info_lengths`; risks are pinning large user buffers and the direct array index `optname - RDS_INFO_FIRST`, which assumes callers are prevalidated.

## `sources/bpf-next/net/rds/info.h`
- Purpose: public interface for the RDS info snapshot subsystem.
- Important symbols: `struct rds_info_lengths`, opaque `struct rds_info_iterator`, callback typedef `rds_info_func`, and exported helper prototypes.
- Dependencies/integration/risks: included by `rds.h` and producers/consumers of info records; important study note is the contract that producers must always set `lens` even when they do not copy payload.

## `sources/bpf-next/net/rds/loop.c`
- Purpose: loopback transport implementation that short-circuits send to receive for local delivery while still fitting the generic transport model.
- Important symbols: `rds_loop_xmit` reuses the embedded `rm->m_inc`, calls `rds_recv_incoming`, and immediately drops acked sends; connection tracking is via `struct rds_loop_connection` on `loop_conns`; netns cleanup uses `pernet_operations`.
- Dependencies/integration/risks: integrates as `rds_loop_transport` with custom `inc_free` and no generic RDMA/TCP path; unload path sets `rds_loop_unloading` and destroys outstanding conns; risk is transport asymmetry, since loopback bypasses normal xmit/refill/ack machinery.

## `sources/bpf-next/net/rds/loop.h`
- Purpose: minimal loopback transport declarations.
- Important symbols: `extern struct rds_transport rds_loop_transport`, `rds_loop_net_init`, `rds_loop_net_exit`, `rds_loop_exit`.
- Dependencies/integration/risks: simple interface surface; useful mainly to find module lifecycle entry points.

## `sources/bpf-next/net/rds/message.c`
- Purpose: core `rds_message` allocation, lifetime, header/extension encoding, user-copy and zerocopy payload setup, and flush/unmap wait semantics.
- Important symbols: `rds_message_alloc`/`rds_message_alloc_sgs`; extension helpers `rds_message_add_extension`, `rds_message_next_extension`, `rds_message_add_rdma_dest_extension`; lifecycle in `rds_message_put` -> `rds_message_purge`; zerocopy completion path via `rds_rm_zerocopy_callback`.
- Dependencies/integration/risks: central to send path, loopback, RDMA, atomic ops, and recv-to-user copies; header extension packing is limited by `RDS_HEADER_EXT_SPACE`; risks are refcount ownership across socket/transport, mixed page ownership for zerocopy vs copied payloads, and silent extension drop when space runs out.

## `sources/bpf-next/net/rds/page.c`
- Purpose: page and partial-page allocation helper for message and receive fragments, with per-CPU cached page remainders to reduce waste.
- Important symbols: per-CPU `struct rds_page_remainder`; `rds_page_remainder_alloc` chooses whole-page allocation or sub-page slices aligned to 8 bytes; `rds_page_exit` frees cached remainder pages.
- Dependencies/integration/risks: used by message copy-in and IB receive fragment allocation; assumes read-only transmission of handed-out slices; risk is subtle lifetime coupling because multiple SG entries can share one backing page via extra `get_page()` refs.

## `sources/bpf-next/net/rds/rdma.c`
- Purpose: transport-agnostic RDMA memory-region registration/freeing, per-socket MR lookup tree, user page pinning, and control-message parsing for RDMA/atomic operations.
- Important symbols: `__rds_rdma_map` builds `struct rds_mr`, pins pages or falls back to ODP, calls transport `get_mr`, and inserts by `r_key` into `rs_rdma_keys`; `rds_rdma_unuse` enforces use-once/invalidate semantics; `rds_cmsg_rdma_args`, `rds_cmsg_rdma_map`, `rds_cmsg_rdma_dest`, `rds_cmsg_atomic` populate `rm->rdma`/`rm->atomic`.
- Dependencies/integration/risks: bridges socket API structures from `<linux/rds.h>` to transport callbacks in `rds.h`; depends on `message.c` SG allocation and transport `sync_mr`/`free_mr`; risks are long-term page pinning, RB-tree refcount discipline, and ODP fallback behavior differing from traditional GUP-backed mappings.

## `sources/bpf-next/net/rds/rdma_transport.c`
- Purpose: module entry/exit and RDMA CM listener/event glue for the IB/RDMA transport.
- Important symbols: `rds_rdma_cm_event_handler_cmn` dispatches CM events into transport hooks (`cm_handle_connect`, `cm_initiate_connect`, `cm_connect_complete`) and handles reject/drop cases; `rds_rdma_listen_init_common` sets up listeners; module init/exit wrap `rds_ib_init`/`rds_ib_exit`.
- Dependencies/integration/risks: tied to `rdma_cm`, `rds_ib_transport`, and connection state locks in `rds_connection`; two listeners preserve IPv4/IPv6 compatibility; risk is event-driven state races, especially when `cm_id->context` no longer matches `i_cm_id`.

## `sources/bpf-next/net/rds/rdma_transport.h`
- Purpose: shared constants and prototypes for RDMA transport setup.
- Important symbols: `RDS_CM_PORT`, `RDS_RDMA_RESOLVE_TIMEOUT_MS`, `RDS_RDMA_REJ_INCOMPAT`, CM handler prototypes, and `rds_ib_init`/`rds_ib_exit` declarations.
- Dependencies/integration/risks: encapsulates compatibility constants; study note is the dual-port compatibility story (`RDS_PORT` vs `RDS_CM_PORT`) reflected here and in `rds.h`.

## `sources/bpf-next/net/rds/rds.h`
- Purpose: core RDS internal ABI: protocol constants, headers/extensions, connection/socket/message/MR/transport structs, flags, helper macros, and subsystem prototypes.
- Important symbols: `struct rds_connection`/`rds_conn_path`, `struct rds_message`, `struct rds_transport`, `struct rds_header`, RDMA cookie helpers, message flags, protocol/version constants, and inline state helpers like `rds_conn_up`.
- Dependencies/integration/risks: this is the cross-module contract for nearly every file here; `rds_single_path.h` overlays `c_path[0]` onto legacy field names; high-risk study areas are flag semantics, ownership/refcount rules, and transport callback expectations because mismatches propagate system-wide.

## `sources/bpf-next/net/rds/rds_single_path.h`
- Purpose: compatibility macro layer mapping legacy single-path field names onto `c_path[0]`.
- Important symbols: aliases like `c_transport_data`, `c_flags`, `c_send_w`, `c_lock`, `c_next_tx_seq`.
- Dependencies/integration/risks: lets single-path code compile against the newer multipath-aware `struct rds_connection`; risk is readability and hidden coupling, since field-like identifiers are actually macros into path zero.

## `sources/bpf-next/net/rds/recv.c`
- Purpose: generic receive-side delivery from transport-provided `rds_incoming` objects to bound sockets, plus ping/pong handshake handling, congestion accounting, control-message export, and recv queue draining.
- Important symbols: `rds_recv_incoming` validates sequence progression, handles ping/probe control packets, processes extension headers via `rds_recv_incoming_exthdrs`, and enqueues to `rs_recv_queue`; `rds_recvmsg` serves data, notifications, congestion cmsgs, timestamps, and zerocopy completions; `rds_recv_hs_exthdrs` updates multipath/peer-generation state.
- Dependencies/integration/risks: central bridge between transports (`loop`, IB, TCP via callbacks) and socket-visible behavior; uses `rds_find_bound`, congestion map helpers, and `message.c` extension parsing; risks are receive-queue races with socket teardown, frag retransmit handling via `RDS_FLAG_RETRANSMITTED`, and handshake state changes affecting multipath fan-out.
