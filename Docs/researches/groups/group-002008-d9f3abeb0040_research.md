## `sources/bpf-next/drivers/infiniband/sw/rdmavt/qp.c`
- Purpose: core rdmavt queue-pair implementation. It owns QP number allocation, QP lifecycle, send/recv posting, RC timers, loopback execution, receive-queue allocation, error/reset flows, and the adaptive working-set heuristic for SGE copies.
- Important symbols: `ib_rvt_state_ops` encodes allowed operations per IB QP state; `rvt_create_qp()/rvt_modify_qp()/rvt_destroy_qp()/rvt_query_qp()` are the verbs entry points; `alloc_qpn()/rvt_free_qpn()` manage bitmap-based QPN allocation; `_rvt_reset_qp()/rvt_error_qp()` are the main teardown/error transitions; `rvt_post_send()/rvt_post_recv()/rvt_post_srq_recv()` implement WR enqueue; `rvt_ruc_loopback()` executes same-device RC/UC traffic without the wire.
- Dependencies: heavily uses driver callbacks in `rdi->driver_f` for device-specific send scheduling, quiesce/reset, PMTU translation, private-QP allocation, and retry restart; depends on RDMA core types/helpers, RCU, timers, mmap helpers, MR reference helpers, CQ helpers, and tracepoints.
- Integration role: this is the transport-neutral verbs layer shared by software and hardware drivers using rdmavt. `vt.c` wires these functions into `ib_device_ops`; `rc.c` adds RC credit/AETH helpers; `srq.c` shares receive-queue machinery; trace headers instrument send/completion/timer paths.
- Risks: concurrency is the dominant complexity. Lock ordering across `r_lock`, `s_hlock`, `s_lock`, RCU table membership, timer callbacks, and user-mapped queue state must stay consistent. `rvt_cast_sge()` documents an ABI/layout dependency on internal structs matching `struct ib_sge`. The WSS cleaner is intentionally approximate and atomic-only.
- Study notes: follow lifecycle in this order: `rvt_driver_qp_init()` -> `rvt_create_qp()` -> `rvt_modify_qp(RESET->INIT->RTR/RTS)` -> `rvt_post_send/recv()` -> completion/error/reset -> `rvt_destroy_qp()`. For data movement, pair `rvt_post_one_wr()` with `rvt_send_complete()` and `rvt_copy_sge()`.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/qp.h`
- Purpose: public local declarations for rdmavt QP and receive-queue helpers.
- Important symbols: prototypes for QP verbs entry points, WSS init/exit, and shared receive-queue allocator `rvt_alloc_rq()`.
- Dependencies: includes `<rdma/rdmavt_qp.h>`, so most data structures live in shared RDMA headers rather than here.
- Integration role: consumed by `vt.h`, `srq.c`, and other rdmavt modules to call QP-layer services.
- Risks: thin header; correctness depends on matching external struct definitions and the implementation in `qp.c`.
- Study notes: use this as the index for which QP operations rdmavt exports upward into device registration.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/rc.c`
- Purpose: RC-specific helpers for AETH credit encoding/decoding and SGE rewind.
- Important symbols: `rvt_compute_aeth()` encodes MSN plus receive credits; `rvt_get_credit()` updates sender-side credit state and may wake the send engine; `rvt_restart_sge()` rewinds an in-flight WQE’s SGE cursor.
- Dependencies: relies on `rvt_get_rq_count()`, queue state from `qp->r_rq`, and send scheduling through `rdi->driver_f.schedule_send`.
- Integration role: complements `qp.c`’s RC retry/timer logic by handling AETH flow control and read retry restart.
- Risks: credit computation intentionally tolerates non-atomic head/tail reads, so credits are approximate under races; correct MSN comparison semantics are essential.
- Study notes: read beside `qp.c` timer/retry code and the AETH tables there.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/srq.c`
- Purpose: shared receive queue creation, resize/modify, query, and destruction for rdmavt.
- Important symbols: `rvt_create_srq()`, `rvt_modify_srq()`, `rvt_query_srq()`, `rvt_destroy_srq()`, plus `rvt_driver_srq_init()` for per-device counters.
- Dependencies: reuses `rvt_alloc_rq()` from `qp.c`, mmap helpers for userspace queue exposure, and device accounting in `rvt_dev_info`.
- Integration role: provides SRQ verbs backing for `vt.c`; QP receive paths in `qp.c` consume SRQ queues via the same `rvt_rq`/`rvt_rwqe` layout.
- Risks: resize path copies live queue contents while validating user-visible head/tail pointers; user-mapped SRQs depend on offset handoff through `ib_udata`.
- Study notes: compare the SRQ resize/copy path with the simpler non-shared QP RQ setup in `rvt_create_qp()`.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/srq.h`
- Purpose: local SRQ API surface for rdmavt.
- Important symbols: prototypes for SRQ verbs handlers and `rvt_driver_srq_init()`.
- Dependencies: includes `<rdma/rdma_vt.h>`.
- Integration role: imported by `vt.h` so SRQ operations can be installed into the common device ops.
- Risks: none beyond keeping prototypes aligned with `srq.c`.
- Study notes: header is only an index; the queue semantics live in `srq.c` and shared queue structs.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/trace.c`
- Purpose: emits the actual tracepoint definitions for the rdmavt trace headers.
- Important symbols: `#define CREATE_TRACE_POINTS` before including `trace.h`.
- Dependencies: all event classes are defined in the included trace headers.
- Integration role: single compilation unit that instantiates tracepoints referenced throughout rdmavt.
- Risks: standard Linux tracing pattern; multiple-definition issues would appear if another TU also defined `CREATE_TRACE_POINTS`.
- Study notes: read with `trace.h` to understand the trace namespace split.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/trace.h`
- Purpose: umbrella include for all rdmavt tracepoint families.
- Important symbols: `RDI_DEV_ENTRY`/`RDI_DEV_ASSIGN` helpers standardize device-name fields across events.
- Dependencies: includes `trace_rvt.h`, `trace_qp.h`, `trace_tx.h`, `trace_mr.h`, `trace_cq.h`, `trace_rc.h`.
- Integration role: lets core modules include one header and use all trace events.
- Risks: macro namespace is shared across trace headers; ordering matters.
- Study notes: good top-level map of tracing coverage areas.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/trace_cq.h`
- Purpose: tracepoint definitions for CQ creation and CQ entry/poll events.
- Important symbols: `rvt_create_cq`, `rvt_cq_enter`, `rvt_cq_poll`; event classes capture CQ mmap status, vector selection, WC fields, and immediate data.
- Dependencies: RDMA CQ/WC structs and `RDI_DEV_ENTRY` helpers.
- Integration role: instruments CQ lifecycle and completion traffic used by QP/SRQ/MR paths.
- Risks: decoding depends on WC opcode stability; printed user-CQ state is pointer-based (`ip` presence) rather than semantic.
- Study notes: useful when following completion generation from `rvt_cq_enter()` callers.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/trace_mr.h`
- Purpose: tracepoints for MR page mapping and SGE validation/building.
- Important symbols: `rvt_mr_page_seg`, `rvt_mr_fmr_seg`, `rvt_mr_user_seg`, `rvt_sge_adjacent`, `rvt_sge_new`, `rvt_map_mr_sg`.
- Dependencies: RDMA MR types, `mr.h`, page conversion helpers, and device-name macros.
- Integration role: gives visibility into MR backing layout and SGE construction that underpins send/recv data movement.
- Risks: `virt_to_page(v)` in trace assignment assumes valid virtual mappings for traced addresses; intended for debug, not core logic.
- Study notes: pair with `rvt_lkey_ok()`/MR code elsewhere to see where these tracepoints would fire.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/trace_qp.h`
- Purpose: tracepoints for QP hash-table membership and RNR timer actions.
- Important symbols: `rvt_qpinsert`, `rvt_qpremove`, `rvt_rnrnak_add`, `rvt_rnrnak_timeout`, `rvt_rnrnak_stop`.
- Dependencies: QP state fields and `hrtimer` pointer exposure.
- Integration role: useful for observing QP registration/removal and receiver-not-ready backoff transitions in `qp.c`.
- Risks: timer traces report raw `s_flags`; interpretation requires reading QP flag definitions outside this subset.
- Study notes: directly matches the `rvt_add_rnr_timer()` and `rvt_stop_rnr_timer()` paths.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/trace_rc.h`
- Purpose: RC retry-timeout tracepoints.
- Important symbols: `rvt_rc_timeout` event logs QPN plus sender/receiver PSN state.
- Dependencies: QP PSN fields and `RDI_DEV_ENTRY`.
- Integration role: instrumented from `rvt_rc_timeout()` in `qp.c`.
- Risks: snapshot can race with live state changes; intended for diagnosis.
- Study notes: this is the best compact view of RC retry state evolution.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/trace_rvt.h`
- Purpose: generic device-level debug tracepoint family.
- Important symbols: `rvt_dbg` logs a device plus arbitrary message string.
- Dependencies: `struct rvt_dev_info` and device-name helper macros.
- Integration role: used in registration/unregistration flow in `vt.c`.
- Risks: string-based tracing is less structured than other event families.
- Study notes: minimal but useful for coarse lifecycle checkpoints.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/trace_tx.h`
- Purpose: tracepoints for send posting and send completion.
- Important symbols: `rvt_post_one_wr` captures WQE metadata, queue indices, opcode, SSN/PSN, and SGE counts; `rvt_qp_send_completion` traces completion-side dequeue.
- Dependencies: QP/WQE internals and WR opcode symbolic formatting.
- Integration role: mirrors the main send path in `rvt_post_one_wr()` and `rvt_send_complete()`.
- Risks: field interpretation depends on understanding reserved-operation accounting and queue wrap semantics.
- Study notes: the fastest way to correlate posted WRs with completion advancement.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/vt.c`
- Purpose: rdmavt module entry/exit and the common `ib_device_ops` registration layer that exposes QP/SRQ/CQ/AH/MR/PD functionality to RDMA core.
- Important symbols: `rvt_dev_ops` installs nearly all verbs hooks; `rvt_register_device()` validates driver callback support, initializes subsystems, sets uverbs command mask, and registers with IB core; `rvt_alloc_device()/rvt_dealloc_device()` wrap device allocation; `rvt_query_*` and port/device helpers are generic implementations.
- Dependencies: depends on every local subsystem header and many driver callbacks in `rdi->driver_f`; registration order matters: QP, SRQ, multicast, MR, WSS, then IB core registration.
- Integration role: this is the hub between concrete low-level drivers and the shared software transport library. Drivers populate `rvt_dev_info`, callbacks, and port data; `vt.c` turns that into a usable RDMA device.
- Risks: `check_support()` hard-codes callback requirements per verb. Missing or inconsistent callbacks make registration fail early. Cleanup unwinds only some initialized subsystems, so init ordering is important.
- Study notes: start here to understand subsystem ownership, object sizes (`INIT_RDMA_OBJ_SIZE`), and which rdmavt pieces are mandatory versus driver-supplied.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/vt.h`
- Purpose: umbrella local include plus rdmavt logging helpers.
- Important symbols: `rvt_pr_info/warn/err` macros route messages through the driver’s PCI device and IB device name; `ibport_num_to_idx()` converts 1-based IB ports to 0-based arrays.
- Dependencies: includes all major local subsystem headers.
- Integration role: shared convenience layer across rdmavt modules.
- Risks: logging macros assume `driver_f.get_pci_dev()` is valid; that requirement is enforced in `check_support(MISC)`.
- Study notes: useful only as glue; most real behavior lives in included modules.

## `sources/bpf-next/drivers/infiniband/sw/rxe/Kconfig`
- Purpose: build-time configuration for the software RoCE driver.
- Important symbols/config: `CONFIG_RDMA_RXE` is a tristate, requires `INET`, `PCI`, `INFINIBAND`, `64BIT`, and `INFINIBAND_VIRT_DMA`; selects `NET_UDP_TUNNEL` and `CRC32`.
- Dependencies: docs reference rdma-core userspace support (`librxe`) and the RXE wiki.
- Integration role: gates compilation of the entire `drivers/infiniband/sw/rxe` subtree.
- Risks: explicit `64BIT` dependency matters because ABI version comments in `rxe.h` mention 32-bit layout differences.
- Study notes: the dependencies explain why RXE relies on software DMA and UDP/IP infrastructure.

## `sources/bpf-next/drivers/infiniband/sw/rxe/Makefile`
- Purpose: object list for the RXE kernel module.
- Important symbols/config: `rdma_rxe-y` enumerates transport, verbs, queue, MR, multicast, mmap, network, and namespace objects; `rxe_odp.o` is conditional on `CONFIG_INFINIBAND_ON_DEMAND_PAGING`.
- Dependencies: tied directly to `CONFIG_RDMA_RXE`.
- Integration role: exposes subsystem composition and optional ODP support.
- Risks: ordering can matter for human understanding more than build semantics.
- Study notes: use as a module map before diving into file-level behavior.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe.c`
- Purpose: top-level RXE device/module lifecycle, device/port parameter initialization, and RDMA link registration.
- Important symbols: `rxe_init_device_param()` fills `ib_device_attr`; `rxe_init_port_param()`/`rxe_set_mtu()` configure port state; `rxe_add()` creates a device on a netdev; `rxe_newlink()/rxe_dellink()` implement `rdma_link_ops`; module init allocates workqueue, namespace, notifier, and link registration.
- Dependencies: network stack, namespace support, workqueue support, pool init helpers, and optional ODP via `rxe_ib_dev_odp_ops`.
- Integration role: this is the RXE-specific analog to rdmavt’s `vt.c`, but for a pure software RoCE device tied to a Linux netdev.
- Risks: netdev lifecycle integration is central; creation is rejected on VLAN devices. ODP capabilities are conditionally advertised and extra ops are installed only when enabled.
- Study notes: read together with `rxe.h` and `rxe_loc.h` to understand which subsystems are initialized here versus elsewhere.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe.h`
- Purpose: top-level RXE public/local header with logging macros, ABI version, and a few exported helpers.
- Important symbols: `RXE_UVERBS_ABI_VERSION`, `RXE_ROCE_V2_SPORT`, extensive `rxe_dbg_*` / `rxe_err_*` / `rxe_info_*` macros, `rxe_get_dev_from_net()`.
- Dependencies: pulls in core IB/RDMA headers plus many RXE local headers.
- Integration role: shared include for most RXE files; centralizes logging format and external helper declarations.
- Risks: comments note ABI version 1 vs 2 layout differences on 32-bit, while Kconfig limits RXE to 64-bit here.
- Study notes: useful orientation for RXE object naming (`to_rdev`, `to_rqp`, etc. come from other headers not shown here).

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_av.c`
- Purpose: address-vector and AH attribute conversion/validation for RoCE addressing.
- Important symbols: `rxe_init_av()`, `rxe_av_chk_attr()`, `rxe_ah_chk_attr()`, `rxe_av_from_attr()`, `rxe_av_to_attr()`, `rxe_av_fill_ip_info()`, `rxe_get_av()`.
- Dependencies: `rdma_ah_attr`, GID/GRH helpers, RXE AH/QP types, and the AH pool for UD sends.
- Integration role: bridges verbs-facing AH attributes into RXE’s internal address-vector structure used by packet preparation and send paths.
- Risks: validation is largely about GRH/SGID/network-type correctness. `rxe_get_av()` has separate paths for RC/UC, kernel/provider UD, and “old user provider” UD, so behavior is mode-sensitive.
- Study notes: pair with packet construction code and QP setup when tracing where destination MAC/IP info comes from.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_comp.c`
- Purpose: RXE send completer state machine. It consumes response packets, advances WQEs, handles ACK/NAK/RNR/timeout/retry semantics, and posts send completions.
- Important symbols: `enum comp_state`; `retransmit_timer()`; `rxe_comp_queue_pkt()`; `rxe_completer()` main loop; helpers `check_psn()`, `check_ack()`, `do_read()`, `do_atomic()`, `complete_ack()`, `complete_wqe()`, `flush_send_queue()`.
- Dependencies: QP state/task infrastructure, packet decode helpers from `rxe_hdr.h`, CQ posting, DMA copy helpers, timers, and device counters.
- Integration role: core RC requester-side reliability logic for RXE. It complements requester/sender/receiver paths declared in `rxe_loc.h`.
- Risks: highly stateful and concurrency-sensitive. Retry counters, timer-driven retries, RNR backoff, SQ draining notifications, and mixed kernel/user CQE formatting all interact. There is an explicit `TODO` near the RNR timer about destroy-QP protection.
- Study notes: start from `rxe_completer()` and treat the enum as a finite-state-machine map. Cross-check AETH handling with `rxe_hdr.h`.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_cq.c`
- Purpose: RXE completion-queue allocation, resize, posting, and cleanup.
- Important symbols: `rxe_cq_from_init()`, `rxe_cq_resize_queue()`, `rxe_cq_post()`, `rxe_cq_cleanup()`.
- Dependencies: RXE queue abstraction, mmap helper `do_mmap_info()` from code outside this subset, CQ lock, and IB CQ event handlers.
- Integration role: common completion sink for requester/completer/receiver paths across RXE.
- Risks: CQ full handling posts `IB_EVENT_CQ_ERR` and stops enqueue. User/kernel CQE layout depends on `cq->is_user` and external queue buffer format.
- Study notes: compare with rdmavt traceable CQ flow; RXE uses its own queue abstraction instead of `rvt_cq_enter()`.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_hdr.h`
- Purpose: packet metadata carrier plus inline accessors/builders for RoCE transport headers.
- Important symbols: `struct rxe_pkt_info` fits inside `skb->cb`; header structs for BTH, RDETH, DETH, RETH, FETH, ATMETH, AETH, ATMACK, IMMDT, IETH; accessors like `bth_psn()`, `aeth_syn()`, `reth_rkey()`, `payload_addr()`, `payload_size()`.
- Dependencies: relies on `rxe_opcode[]` metadata defined elsewhere for per-opcode header offsets/lengths; assumes `skb->cb` is large enough.
- Integration role: foundational binary/protocol layer for RXE packet encode/decode, used by sender/receiver/completer and ICRC generation.
- Risks: ABI/protocol correctness is concentrated here. Bit masks, endianness, reserved-bit handling, and `BUILD_BUG_ON(sizeof(struct rxe_pkt_info) > sizeof(skb->cb))` are critical.
- Study notes: this is the most important file for on-wire format understanding. Read it before completer/requester logic.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_hw_counters.c`
- Purpose: exposes RXE software counters through RDMA HW stats APIs.
- Important symbols: `rxe_counter_descs[]`, `rxe_ib_get_hw_stats()`, `rxe_ib_alloc_hw_port_stats()`.
- Dependencies: counter enum from `rxe_hw_counters.h`, atomic64 device counters, RDMA stats allocation helpers.
- Integration role: user-visible operational telemetry for retries, packet counts, RNR, sequence errors, etc.
- Risks: stats are simple snapshots; port argument is validated but counters are device-global in this code.
- Study notes: use the descriptor names to interpret counter increments in completer/receiver/requester paths.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_hw_counters.h`
- Purpose: RXE counter enum and stats function declarations.
- Important symbols: `enum rxe_counters` defines the exported counter ordering; `RXE_NUM_OF_COUNTERS` is used in a `BUILD_BUG_ON`.
- Dependencies: paired directly with `rxe_hw_counters.c`.
- Integration role: shared contract between counter producers and the RDMA stats export path.
- Risks: enum order must stay synchronized with `rxe_counter_descs[]`.
- Study notes: treat as the canonical counter index list.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_icrc.c`
- Purpose: RoCE ICRC generation and validation.
- Important symbols: `rxe_icrc_hdr()` normalizes IPv4/IPv6+UDP+BTH fields before CRC; `rxe_icrc_check()` validates the received CRC; `rxe_icrc_generate()` writes the outgoing CRC.
- Dependencies: `crc32_le`, packet/header accessors from `rxe_hdr.h`, skb IP header helpers, and opcode metadata for header lengths.
- Integration role: enforces wire-format integrity for RXE packets.
- Risks: correctness depends on masking the exact required fields (`ttl/hop_limit`, checksum, traffic class/flow label, BTH reserved bits). Small mistakes would break interoperability.
- Study notes: good file for protocol study because it shows precisely which fields are considered mutable versus protected by ICRC.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_loc.h`
- Purpose: internal cross-module interface for RXE.
- Important symbols: prototypes for AV, CQ, multicast, mmap, MR/MW, net, QP, SRQ, requester/sender/receiver/completer, ICRC, and optional ODP helpers; includes several useful inline QP helpers.
- Dependencies: spans the whole RXE implementation.
- Integration role: main internal contract header tying all RXE source files together.
- Risks: broad surface area means prototype drift is a maintenance risk; conditional ODP stubs must match call expectations.
- Study notes: use this as the navigation index for RXE subsystem boundaries.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_mcast.c`
- Purpose: RXE multicast-group membership management using `rxe_mcg` groups and per-QP `rxe_mca` attachments.
- Important symbols: `rxe_lookup_mcg()`, `rxe_attach_mcast()`, `rxe_detach_mcast()`, `rxe_get_mcg()`, and RB-tree helpers `__rxe_insert_mcg()/__rxe_remove_mcg()`.
- Dependencies: netdev multicast list ops (`dev_mc_add/del`), RB tree, kref, QP refs, and device multicast capability limits.
- Integration role: provides the multicast verbs attach/detach implementation and receive-side replication lookup structure.
- Risks: refcounting and lock discipline are central. There is speculative allocation plus lock-time recheck in both group and attachment creation. Capability counters enforce per-device and per-group limits.
- Study notes: the file comment is accurate and worth following; the two-layer `mcg`/`mca` model is the key concept.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_mmap.c`
- Purpose: userspace mmap support for RXE queues and similar vmalloc-backed objects.
- Important symbols: `struct rxe_mmap_info`, `rxe_create_mmap_info()`, `rxe_mmap()`, `rxe_mmap_release()`, VMA open/close handlers.
- Dependencies: vmalloc-backed buffers, `ib_ucontext`, pending-mmap lists protected by `pending_lock`, and VMA remap helpers.
- Integration role: enables userspace verbs consumers to map CQ/QP/SRQ buffers allocated in the kernel.
- Risks: lifetime is reference-counted across object ownership and VMA mappings. `rxe_mmap()` trusts offset matching against a pending list; incorrect offset or size is rejected.
- Study notes: compare conceptually with rdmavt’s mmap-info usage; both stage objects on a pending list until userspace calls `mmap()`.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_mr.c`
- Purpose: RXE memory-region implementation, including user/DMA/fast MR setup, SG page mapping, data copy, persistent-memory flush, atomic operations, and MR lookup/invalidation.
- Important symbols: `rxe_mr_init_*`, `rxe_map_mr_sg()`, `rxe_mr_copy()`, `copy_data()`, `rxe_flush_pmem_iova()`, `rxe_mr_do_atomic_op()`, `rxe_mr_do_atomic_write()`, `lookup_mr()`, `rxe_invalidate_mr()`, `rxe_reg_fast_mr()`.
- Dependencies: `ib_umem`, SG tables, page mapping, ODP stubs/helpers, PMEM detection via `region_intersects`, atomic lock `atomic_ops_lock`, and pool/refcount infrastructure.
- Integration role: this is the RXE data-plane memory translator. QP send/receive/completion paths depend on its MR access checks and copy routines.
- Risks: page-size compatibility and iova-to-page translation are subtle, especially when MR page size differs from `PAGE_SIZE`. Atomic operations require alignment and valid state. PMEM flush support depends on access flags and page classification.
- Study notes: the comments around `rxe_mr_iova_to_index()`, `rxe_set_page()`, and MR page-size cases are the key study material. This file also exposes the local/remote key security model through `lookup_mr()`.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_mw.c`
- Purpose: RXE memory-window support for type 1 and type 2 MWs, including bind and invalidate flows.
- Important symbols: `rxe_alloc_mw()/rxe_dealloc_mw()`, `rxe_bind_mw()`, `rxe_invalidate_mw()`, `rxe_lookup_mw()`, and the validation helpers `rxe_check_bind_mw()` / `rxe_check_invalidate_mw()`.
- Dependencies: MW and MR pools, PD/QP ownership, MR bind access flags, and per-MW spinlock serialization.
- Integration role: extends MR access control with temporary windowed remote access, matching verbs semantics.
- Risks: type-1 vs type-2 rules differ materially. Bind correctness depends on PD match, MR bind permission, address-range checks, and MW state. Type-2 MWs also pin the owning QP until invalidated/cleaned up.
- Study notes: the validation comments cite specific spec rules (`C10-*`, `o10-*`), making this a good focused file for verbs semantic study.
