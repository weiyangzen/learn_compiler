## `sources/bpf-next/drivers/infiniband/sw/siw/siw.h`
- Purpose: central public/private header for the SoftiWARP (`siw`) driver. It defines device/resource limits, core object layouts, queue/RDMA state machines, helper macros, CRC helpers, and cross-file function declarations.
- Important symbols/configuration: `SIW_MAX_*` limits bound QPs/CQs/MRs/SRQs; `siw_device`, `siw_qp`, `siw_cq`, `siw_srq`, `siw_mem`, `siw_mr`, `siw_rx_stream`, `siw_iwarp_tx` are the core runtime objects; `enum siw_qp_state`, `siw_qp_attr_mask`, `siw_access_state`, `siw_wr_state` drive transitions and completion/error handling.
- Dependencies/integration: pulls in RDMA core (`ib_verbs.h`, `restrack.h`), socket/SKB/CRC kernel APIs, user ABI (`rdma/siw-abi.h`), and iWARP protocol definitions from local `iwarp.h`. Most `.c` files in this subset include it.
- Risks: many hot-path fields are shared across socket callbacks, workqueues, and TX threads; correctness depends on lock/refcount discipline (`kref`, `rw_semaphore`, spinlocks, RCU, `READ_ONCE`/`WRITE_ONCE`). Queue helpers assume power-of-two sizes and valid producer/consumer protocols.
- Study notes: start here to map object ownership and lifetime. The inline helpers show the expected queue model, CRC model, and xarray-based object lookup pattern used throughout the driver.

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_cm.c`
- Purpose: implements connection management over TCP for SoftiWARP, including active connect, passive listen/accept, MPA request/reply handshake, CEP lifecycle, socket callback swapping, and CM workqueue processing.
- Important symbols/configuration: `rtr_type` and `relaxed_ird_negotiation` shape MPAv2 peer-to-peer/RTR behavior; `siw_connect`, `siw_accept`, `siw_reject`, `siw_create_listen`, `siw_destroy_listen` are the RDMA CM entry points; `siw_cm_queue_work()` drives serialized handling via `siw_cm_wq`.
- Dependencies/integration: depends on `siw_cm.h` CEP definitions, `siw.h` QP/socket callbacks, TCP socket APIs, and RDMA IWCM events. It hands off established sockets to QP RX/TX callbacks and reports state back through `iw_cm_id->event_handler`.
- Risks: heavy state/refcount coordination around `cep->state`, `cep->listen_cep`, `cep->cm_id`, `cep->qp`, socket callback replacement, and delayed-work cancellation. Error paths are dense; double-put or stale callback/socket association bugs would be easy here.
- Study notes: trace the passive path as `LISTENING -> ACCEPT work -> AWAIT_MPAREQ -> CONNECT_REQUEST -> accept/reject`; active path as `CONNECTING -> AWAIT_MPAREP -> CONNECT_REPLY/ESTABLISHED`. The `siw_cm_work_handler()` switch is the control center.

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_cm.h`
- Purpose: declares connection-endpoint (`siw_cep`) state, MPA handshake storage, CM work item types, timeout constants, and CM API prototypes.
- Important symbols/configuration: `enum siw_cep_state` defines the CM state machine; `struct siw_mpa_info` stores MPA headers/private data/v2 control; `MPAREQ_TIMEOUT` and `MPAREP_TIMEOUT` set responder/initiator handshake deadlines.
- Dependencies/integration: imports socket/TCP and IW CM headers; `sk_to_qp()` and `sk_to_cep()` macros are the bridge from `sk_user_data` to SIW objects and are used in both CM and QP socket callbacks.
- Risks: `provider_data`/`sk_user_data` conventions are subtle and overloaded; callers must respect the documented meaning differences between listener IDs, passive accepted IDs, and active IDs.
- Study notes: read this before `siw_cm.c`; it is the minimal map of CEP ownership, workqueue usage, and handshake buffers.

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_cq.c`
- Purpose: CQ consumer-side logic: translate internal CQEs into RDMA core `ib_wc` completions and flush CQ contents.
- Important symbols/configuration: `map_wc_opcode[]` and `map_cqe_status[]` convert SIW opcodes/statuses to RDMA verbs values; `siw_reap_cqe()` is the main poll primitive; `siw_cq_flush()` drains all CQEs.
- Dependencies/integration: consumes `struct siw_cq` and `struct siw_cqe` from `siw.h`; used by polling and destroy/flush flows in `siw_verbs.c`.
- Risks: user-mapped CQ memory is treated as potentially malicious, so opcode/status are range-checked before table indexing. Kernel/user CQ handling diverges, especially around invalidation metadata and `base_qp` references.
- Study notes: useful for understanding completion semantics, especially how user-visible CQ memory differs from kernel-only CQE handling.

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_main.c`
- Purpose: module entry/exit and device registration layer for SoftiWARP. It binds SIW to netdevices, publishes `ib_device_ops`, initializes CM/TX infrastructure, and manages per-CPU TX thread assignment.
- Important symbols/configuration: module-level booleans (`zcopy_tx`, `try_gso`, `loopback_enabled`, `mpa_crc_required`, `mpa_crc_strict`, `siw_tcp_nagle`, `peer_to_peer`) act as global policy knobs; `siw_get_tx_cpu()`/`siw_put_tx_cpu()` implement NUMA-aware QP-to-TX-thread placement.
- Dependencies/integration: integrates with netdevice notifier, RDMA link ops (`siw_newlink`), RDMA core device registration, and TX/CM subsystems from other SIW files.
- Risks: attach/init error unwinding is multi-stage; TX CPU selection depends on thread availability and online CPU topology. `try_gso`/CRC/Nagle globals affect protocol behavior across the whole driver.
- Study notes: this file is the top-level wiring diagram. The `siw_device_ops` table is the fastest way to locate verbs/CM entry points across the subset.

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_mem.c`
- Purpose: memory registration and lookup backend: xarray-based STag lookup, `ib_umem` pinning, PBL allocation/access, memory permission/bounds checks, and WQE memory reference release.
- Important symbols/configuration: `SIW_STAG_MAX_INDEX` defines the 24-bit xarray lookup domain; `siw_mr_add_mem()` allocates and assigns an STag index; `siw_check_mem()` and `siw_check_sge()` enforce PD/permission/bounds checks; `siw_invalidate_stag()` and `siw_mr_drop_mem()` control validity.
- Dependencies/integration: depends on RDMA `ib_umem`, DMA/scatter-gather APIs, and `siw_mem.h`. Called from TX preparation, RX data placement, and verbs MR registration/deregistration.
- Risks: access checking is security-critical. The driver distinguishes full STag equality from index lookup (`stag >> 8`) to catch rekeying. Lifetime is split between xarray presence and `kref`; stale users after invalidation are possible if callers mishandle refs.
- Study notes: follow `siw_check_sge()` into TX/RX call sites to understand how local SGLs become resolved `siw_mem *` references cached inside active WQEs.

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_mem.h`
- Purpose: public header for SIW memory helpers and page-chunk accessors.
- Important symbols/configuration: prototypes for MR/STag helpers; `CHUNK_SHIFT`, `PAGES_PER_CHUNK`, and `siw_get_upage()` define the paged user-memory representation used by `siw_umem`.
- Dependencies/integration: consumed by TX, RX, verbs, and memory implementation files; inline `siw_mem_put()` and `siw_unref_mem_sgl()` centralize reference release.
- Risks: `siw_get_upage()` relies on correct `fp_addr`/`num_pages` bookkeeping from `siw_umem_get()`. Header has a minor typo in the prototype parameter name (`base_dave`), but that is ABI-neutral.
- Study notes: small file, but it explains the two-level page array layout and the release pattern for cached WQE memory references.

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_qp.c`
- Purpose: common QP logic shared by TX/RX: protocol opcode table, socket callbacks after QP takeover, QP state transitions, TERMINATE construction, queue flushing, ORQ/IRQ handling, CQ completion enqueue, and QP xarray lifecycle.
- Important symbols/configuration: `iwarp_pktinfo[]` binds each RDMAP opcode to header templates and RX handlers; `siw_qp_modify()` is the core state machine; `siw_send_terminate()` builds best-effort TERM packets; `siw_sqe_complete()`/`siw_rqe_complete()` publish CQEs.
- Dependencies/integration: bridges CM-controlled sockets to QP RX/TX processing; used by verbs state changes, RX error handling, and TX completion paths.
- Risks: state transitions have side effects outside the QP object (`siw_qp_cm_drop()`), so lock ordering matters. `siw_send_terminate()` reconstructs protocol context from current TX/RX state and can be wrong if state is already partially torn down.
- Study notes: read alongside `siw.h`; this is where abstract states become concrete transitions and completions.

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_qp_rx.c`
- Purpose: receive-path engine for TCP-delivered iWARP traffic. It parses FPDUs, validates DDP/RDMAP headers, places payload into target memory, handles SEND/WRITE/RREQ/RRESP/TERMINATE opcodes, verifies CRC, and completes/fails RDMA messages.
- Important symbols/configuration: `siw_tcp_rx_data()` is the main per-SKB state machine; `siw_proc_send()`, `siw_proc_write()`, `siw_proc_rresp()`, `siw_proc_rreq()`, `siw_proc_terminate()` are opcode handlers; `siw_rdmap_complete()` finalizes messages and drives completions or follow-on read responses.
- Dependencies/integration: uses `iwarp_pktinfo[]`, memory validation helpers from `siw_mem.c`, SRQ/RQ state, and CM/QP error reporting hooks. Called from socket callbacks installed by CM/QP code.
- Risks: highly stateful across fragmented headers/data/trailers and across tagged vs untagged message streams. Bugs here become protocol violations, memory corruption, or stuck ORQ/IRQ state. CRC handling differs for kernel vs user buffers to avoid races with concurrent user writes.
- Study notes: track `srx->state`, `fpdu_part_rcvd/rem`, `frx->first_ddp_seg/more_ddp_segs`, and `ddp_msn/ddp_stag/ddp_to`; those fields explain nearly all control flow.

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_qp_tx.c`
- Purpose: transmit-path engine. It turns active WQEs into iWARP FPDUs, handles inline/short-packet optimization, fragmented sends, zero-copy page splicing, READ response generation, local verbs operations, and per-CPU TX worker scheduling.
- Important symbols/configuration: `siw_qp_prepare_tx()`, `siw_prepare_fpdu()`, `siw_tx_ctrl()`, `siw_tx_hdt()` are the packet builders/senders; `siw_qp_sq_process()` is the core SQ executor; `siw_create_tx_threads()`, `siw_run_sq()`, `siw_sq_start()` implement async TX scheduling.
- Dependencies/integration: depends on memory resolution helpers, QP state/completion code, and TCP socket APIs. Integrates with `siw_get_tx_cpu()` policy from `siw_main.c`.
- Risks: mixed modes (`sendmsg`, `MSG_SPLICE_PAGES`, inline, kmap of user pages) make partial-send accounting tricky. ORQ fencing for READs and loopback READ-response races are explicitly handled and are easy areas for subtle bugs.
- Study notes: follow one outbound WR through `siw_post_send()` in `siw_verbs.c`, then `siw_activate_tx()`, then `siw_qp_sq_process()`. The comments on loopback READs explain why ORQ entries are created before transmission.

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_verbs.c`
- Purpose: RDMA verbs surface for SIW: context/PD/QP/CQ/MR/SRQ creation and destruction, posting send/recv work, mmap of user queues/CQs, query/modify operations, and async event emission.
- Important symbols/configuration: `siw_device_ops` in `siw_main.c` points here for nearly all verbs. Key functions are `siw_create_qp`, `siw_post_send`, `siw_post_receive`, `siw_create_cq`, `siw_reg_user_mr`, `siw_alloc_mr`, `siw_get_dma_mr`, `siw_create_srq`, and event helpers `siw_qp_event`/`siw_cq_event`/`siw_srq_event`.
- Dependencies/integration: ties RDMA core objects to SIW internal structures, uses memory helpers, QP state logic, CQ reaping, and CM hooks. User-mode resources are exposed through `rdma_user_mmap_entry`.
- Risks: many paths distinguish kernel resources from user-mapped queues and reject unsupported combinations. Error unwinding must clean xarray entries, mmap entries, and object counters consistently. `siw_post_send()` mixes immediate validation errors with already-enqueued work.
- Study notes: this is the best file for user-visible semantics. It shows what SIW actually supports: RC QPs only, no resize support in SRQ, limited atomic capability, inline limits, single-SGE READ requests, etc.

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_verbs.h`
- Purpose: declarations for the SIW verbs layer plus a small SGL copy helper.
- Important symbols/configuration: `siw_copy_sgl()` mirrors `ib_sge` into internal `siw_sge`; the rest are prototypes for all verbs/event entry points.
- Dependencies/integration: includes both `siw.h` and `siw_cm.h`, so it is the main cross-subsystem declaration header for verbs-facing implementation files.
- Risks: minimal logic here; note duplicate `siw_query_port` prototype, which is harmless but slightly noisy.
- Study notes: useful as an index of supported verbs operations and event helpers.

## `sources/bpf-next/drivers/infiniband/ulp/Makefile`
- Purpose: build-selection file for InfiniBand upper-layer protocols.
- Important symbols/configuration: `obj-$(CONFIG_INFINIBAND_*) += ...` conditionally includes `ipoib/`, `srp/`, `srpt/`, `iser/`, `isert/`, and `rtrs/`.
- Dependencies/integration: standard kernel Kbuild glue; this file only decides which ULP subdirectories participate in the build.
- Risks: none in code logic; behavior is purely configuration-driven.
- Study notes: included here as build context. It is separate from SIW and shows that `ipoib` is one of several ULP modules under `drivers/infiniband/ulp`.

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/Kconfig`
- Purpose: Kconfig definitions for the IP-over-InfiniBand ULP.
- Important symbols/configuration: `INFINIBAND_IPOIB` enables the driver; `INFINIBAND_IPOIB_CM` enables connected mode; `INFINIBAND_IPOIB_DEBUG` and `INFINIBAND_IPOIB_DEBUG_DATA` compile in debug paths and debugfs exposure.
- Dependencies/integration: depends on `NETDEVICES && INET`; `INFINIBAND_IPOIB_CM` depends on the base option; data-path debug depends on debug support.
- Risks: help text explicitly calls out connected-mode multicast/UD packet-drop caveats and performance impact for data-path debug builds.
- Study notes: this is configuration only, but it explains user-visible operational modes and which optional object files the `ipoib` Makefile may add.

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/Makefile`
- Purpose: Kbuild recipe for the `ib_ipoib` module.
- Important symbols/configuration: always-built objects under `CONFIG_INFINIBAND_IPOIB` are `ipoib_main.o`, `ipoib_ib.o`, `ipoib_multicast.o`, `ipoib_verbs.o`, `ipoib_vlan.o`, `ipoib_ethtool.o`, `ipoib_netlink.o`; optional objects are `ipoib_cm.o` and `ipoib_fs.o`.
- Dependencies/integration: maps directly to Kconfig options from the previous file and controls final module composition.
- Risks: no runtime logic here; the main significance is feature gating by config.
- Study notes: useful for scoping future source review of IPoIB by showing which translation units exist in baseline, connected-mode, and debug builds.
