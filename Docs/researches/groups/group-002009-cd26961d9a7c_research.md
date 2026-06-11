## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_net.c`
- Purpose: RXE network datapath and lifecycle glue. It creates per-netns UDP tunnel sockets for RoCEv2, builds IPv4/IPv6+UDP headers for transmit, strips UDP on receive, manages loopback delivery, and reacts to netdevice state changes.
- Important symbols: `rxe_find_route*()` caches/revalidates `dst_entry` on RC QPs; `rxe_udp_encap_recv()` converts UDP tunnel packets into RXE packet format; `rxe_prepare()` chooses IPv4/IPv6 encapsulation and marks loopback; `rxe_xmit_packet()` gates send on QP state, generates ICRC, and routes to `rxe_send()` or `rxe_loopback()`.
- Dependencies/config: Linux networking (`sk_buff`, routing, UDP tunnel APIs, notifier APIs), RDMA core (`ib_gid_attr`, `ib_dispatch_event`), and RXE internals like `rxe_rcv()`, `rxe_icrc_generate()`, `rxe_ns_pernet_sk{4,6}()`. IPv6 support is conditional on `CONFIG_IPV6`; lock class reclassification is conditional on `CONFIG_DEBUG_LOCK_ALLOC`.
- Integration role: This is the boundary between RXE verbs/QP logic and the kernel IP stack. QPs in `rxe_qp.c` send via sockets prepared here; receive sockets feed packets into `rxe_recv.c`.
- Risks/study notes: Heavy lifetime/refcount coupling exists across `skb->sk`, QP refs, `ib_device_put()`, cached `dst`, and per-netns sockets. `rxe_init_packet()` notes a FIXME about netdev lifetime on `skb->dev`. RC QPs cache routes via `sk_dst_set()`, so route-cookie invalidation paths matter.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_net.h`
- Purpose: Public declarations for RXE network bring-up/teardown and notifier registration.
- Important symbols: `rxe_net_add()`, `rxe_net_del()`, `rxe_register_notifier()`, `rxe_net_init()`, `rxe_net_exit()`.
- Dependencies/config: Pulls in socket and IPv6 network headers plus `linux/module.h`; this is a narrow interface header rather than a policy file.
- Integration role: Used by RXE device init/exit paths to create software RDMA devices over netdevices and manage global notifier state.
- Risks/study notes: Minimal surface; real semantics live in `rxe_net.c`.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_ns.c`
- Purpose: Stores RXE receive sockets per network namespace and hooks them into kernel per-netns registration.
- Important symbols: `struct rxe_ns_sock` holds `rxe_sk4`/`rxe_sk6`; `rxe_ns_exit()` releases tunnel sockets during netns teardown; `rxe_ns_pernet_sk{4,6}()` and setters expose RCU-managed accessors; `rxe_namespace_init()/exit()` register/unregister `pernet_operations`.
- Dependencies/config: Uses `net_generic()`, `register_pernet_subsys()`, RCU primitives, and UDP tunnel teardown. IPv6 pieces are conditional on `CONFIG_IPV6`.
- Integration role: `rxe_net.c` reuses these per-netns sockets instead of creating one socket per device.
- Risks/study notes: Setters call `synchronize_rcu()`, so they are correctness-focused but potentially blocking. Teardown assumes `sk->sk_socket` remains valid at namespace exit.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_ns.h`
- Purpose: Header for per-netns RXE socket accessors and namespace registration.
- Important symbols: `rxe_ns_pernet_sk4()/set_sk4()`, IPv6 variants, `rxe_namespace_init()/exit()`.
- Dependencies/config: Provides inline IPv6 stubs when `CONFIG_IPV6` is disabled.
- Integration role: Lets transport code use IPv6 conditionally without scattering `#ifdef`s into callers.
- Risks/study notes: Header is straightforward; correctness depends on callers respecting socket lifetime and RCU expectations.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_odp.c`
- Purpose: On-demand paging support for RXE memory regions, including page faulting, notifier invalidation, ODP copy helpers, atomics, flush, and `advise_mr` prefetch.
- Important symbols: `rxe_mn_ops` wires `mmu_interval_notifier`; `rxe_odp_map_range_and_lock()` ensures pages are present and locks `umem_mutex`; `rxe_odp_mr_copy()` is the common mapped-copy path; `rxe_odp_atomic_op()` and `rxe_odp_do_atomic_write()` implement ODP-backed atomics; `rxe_ib_advise_mr()` exposes prefetch advice modes.
- Dependencies/config: Requires HMM/MMU notifier APIs and RDMA ODP core (`ib_umem_odp_*`). Feature availability is gated by `CONFIG_INFINIBAND_ON_DEMAND_PAGING`; PMEM flush uses `arch_wb_cache_pmem()`.
- Integration role: Extends the MR subsystem used by responder/requester data movement so normal copy/atomic/flush logic can operate on demand-paged user memory.
- Risks/study notes: Locking is central: several helpers return with `umem_mutex` held and require explicit unlock by callers. Page alignment and PFN validity checks are manual. Atomic operations rely on global `atomic_ops_lock` and page-local mapping discipline.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_opcode.c`
- Purpose: Static opcode metadata tables for work requests and wire packet opcodes.
- Important symbols: `rxe_wr_opcode_info[]` maps `IB_WR_*` verbs to per-QP-type capability masks; `rxe_opcode[]` maps wire opcodes to header masks, header lengths, and per-header offsets.
- Dependencies/config: Depends on `rxe_opcode.h`, `rxe_hdr.h`, and RDMA opcode constants from the core stack.
- Integration role: This table drives request packet construction, receive parsing/validation, and opcode sequencing across `rxe_req.c`, `rxe_recv.c`, and `rxe_resp.c`.
- Risks/study notes: Table correctness is ABI-critical. Newer operations like `IB_WR_FLUSH` and `IB_WR_ATOMIC_WRITE` are wired here; any missing/misaligned `mask`/`length`/`offset` entry can break parsing or header construction.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_opcode.h`
- Purpose: Declares mask enums and metadata structs used to interpret WRs and packet headers.
- Important symbols: `enum rxe_wr_mask`, `enum rxe_hdr_type`, `enum rxe_hdr_mask`, `struct rxe_wr_opcode_info`, `struct rxe_opcode_info`, and `RXE_RDMA_OP_MASK`.
- Dependencies/config: Relies on kernel `BIT()` semantics and RDMA opcode/header conventions.
- Integration role: Shared contract for all code that classifies opcodes, decides legal QP operations, or computes header/payload locations.
- Risks/study notes: Bit positions define protocol semantics across the driver; `RXE_ATOMIC_WRITE_MASK` is intentionally distinct from classic atomic/read/write masks and must be handled everywhere explicitly.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_param.h`
- Purpose: Central default/limit constants for RXE device, port, queue, and timing parameters.
- Important symbols: `rxe_mtu_int_to_enum()` and `eth_mtu_int_to_enum()` convert Ethernet MTU into IB MTU; `enum rxe_device_param`, `enum rxe_port_param`, and `enum rxe_port_info_param` encode defaults such as queue limits, supported device caps, retry-related thresholds, and vendor ID.
- Dependencies/config: Includes user ABI header `rdma_user_rxe.h`; many constants are later copied into `ib_device_attr`/`ib_port_attr`.
- Integration role: Used during device initialization and validation paths such as QP/SRQ/CQ limit checks.
- Risks/study notes: Capability bits advertise optional features (`IB_DEVICE_FLUSH_*`, `IB_DEVICE_ATOMIC_WRITE`, ODP-related access elsewhere); these values must stay consistent with actual implementation.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_pool.c`
- Purpose: Generic indexed object-pool and lifetime management for RXE core objects.
- Important symbols: `rxe_type_info[]` defines per-object size/index ranges/cleanup hooks; `rxe_pool_init()` prepares an xarray-backed pool; `__rxe_add_to_pool()` allocates indices and initializes krefs; `__rxe_cleanup()` erases from lookup space, drops refs, waits for completion, and runs type cleanup; `__rxe_finalize()` publishes finalized objects into the xarray.
- Dependencies/config: Uses `xarray`, `kref`, completions, and cleanup hooks from other RXE modules (`rxe_qp_cleanup`, `rxe_mr_cleanup`, etc.).
- Integration role: This is the shared object registry behind QP/CQ/MR/AH/SRQ allocation, lookup by index/rkey-like spaces, and destruction ordering.
- Risks/study notes: Two-phase add/finalize is important: objects get indices before being publicly discoverable. Cleanup has sleepable vs atomic behavior for AHs. Timeouts during teardown are warned but not fatal, so leak-like states can degrade cleanup semantics.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_pool.h`
- Purpose: Pool API and common embedded element definitions.
- Important symbols: `enum rxe_elem_type`, `struct rxe_pool_elem`, `struct rxe_pool`, and helper macros `rxe_add_to_pool()`, `rxe_get()`, `rxe_put()`, `rxe_cleanup()`, `rxe_finalize()`.
- Dependencies/config: Designed for embedding `struct rxe_pool_elem` inside every managed object type.
- Integration role: Provides the reference-counting and indexed-lookup API used across verbs, responder, QP, and MR code.
- Risks/study notes: Callers must honor the add/finalize split and only expose objects after successful initialization.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_qp.c`
- Purpose: QP creation, initialization, attribute validation/modification, reset/error handling, timers, and final teardown.
- Important symbols: `rxe_qp_chk_init()`/`rxe_qp_chk_attr()` validate verbs-visible constraints; `rxe_qp_from_init()` wires PD/CQs/SRQ, socket, SQ/RQ, and tasks; `rxe_qp_from_attr()` implements state transitions and runtime reconfiguration; `rxe_qp_reset()` and `rxe_qp_error()` coordinate task draining; `rxe_qp_cleanup()` performs deferred teardown in process context.
- Dependencies/config: Uses queue code, task code, timers, address-vector helpers, and send-socket setup. Lockdep socket reclassification is behind `CONFIG_DEBUG_LOCK_ALLOC`.
- Integration role: This is the control-plane owner for QPs; requester/responder code assumes the fields and task/timer/socket setup done here.
- Risks/study notes: State transitions mix spinlock-protected fields with asynchronous workqueue/timer behavior. RC-only resources (`dst_cookie`, retrans/rnr timers, RD atomic resource array) need careful setup and cleanup symmetry.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_queue.c`
- Purpose: Queue allocation, mmap metadata plumbing, reset, resize, and cleanup for shared RXE circular buffers.
- Important symbols: `do_mmap_info()` prepares userspace-visible mmap descriptors; `rxe_queue_init()` rounds element size and slot count to powers of two and allocates `vmalloc_user()` backing; `rxe_queue_resize()` swaps a resized queue in place after copying live entries; `rxe_queue_cleanup()` tears down mapping state.
- Dependencies/config: Uses `vmalloc_user`, RXE mmap helpers (`rxe_create_mmap_info`, `rxe_mmap_release`), and queue shape definitions from `rxe_queue.h`.
- Integration role: Underlies SQ/RQ/CQ/SRQ ring buffers shared between kernel and userspace.
- Risks/study notes: Resizing is lock-sensitive and intentionally swaps headers so existing `struct rxe_queue *` pointers remain valid. Caller-provided locks must match queue ownership rules.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_queue.h`
- Purpose: Inline circular-buffer implementation and ownership rules for driver/client/ULP shared queues.
- Important symbols: `enum queue_type`, `struct rxe_queue`, index helpers (`queue_next_index`, `queue_*_addr`), state helpers (`queue_empty`, `queue_full`, `queue_count`), and producer/consumer advance functions with acquire/release semantics.
- Dependencies/config: Assumes `struct rxe_queue_buf` layout from elsewhere and relies on memory ordering primitives for shared access.
- Integration role: Used everywhere ring buffers appear: SQ, RQ, SRQ, and CQ.
- Risks/study notes: Queue semantics depend on which side owns which index for each `queue_type`; misuse triggers warnings and can corrupt shared state. Capacity is always `slots - 1`.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_recv.c`
- Purpose: Top-level receive path after UDP decapsulation: validate packet headers, identify target QP or multicast group, verify keys/addresses, and enqueue to requester/completer queues.
- Important symbols: `hdr_check()` resolves QP and validates BTH/QPN/type/state; `rxe_chk_dgid()` accepts loopback, multicast, or local-GID-matching traffic; `rxe_rcv()` parses opcode/mask, rejects malformed/unknown packets, checks ICRC, and dispatches; `rxe_rcv_mcast_pkt()` clones multicast packets across attached QPs.
- Dependencies/config: Depends on opcode metadata, header accessors, pool lookups, multicast registry, and `rxe_resp_queue_pkt()` / `rxe_comp_queue_pkt()`.
- Integration role: It is the ingress handoff from network transport to per-QP state machines.
- Risks/study notes: The explicit unknown-opcode guard prevents length underflow/OOB reads during ICRC handling. Refcounting is delicate for multicast clones, QP refs, and `ib_device_put()` on all drop/consume paths.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_req.c`
- Purpose: Requester/send engine: consume send WQEs, enforce ordering/fencing/credits, fragment into wire opcodes, build packets, send them, and manage retry state.
- Important symbols: `req_retry()` rewinds SQ/WQE DMA state after retry; `next_opcode*()` map WRs to correct wire packet sequence; `init_req_packet()` fills BTH and optional headers; `finish_packet()` copies payload or inline data; `rxe_requester()` is the main send-state machine; `rxe_sender()` pairs requester with completer progress.
- Dependencies/config: Uses opcode tables, queue helpers, AV/AH resolution, MR copy helpers, network transmit routines, and QP timers/state.
- Integration role: This is the active transmit datapath for RC/UC/UD/GSI QPs.
- Risks/study notes: Flow control spans several dimensions: RC ack window (`RXE_MAX_UNACKED_PSNS`), RD atomic credits, SQ drain state, and outstanding SKB throttling. UD oversize behavior intentionally fakes success instead of emitting packets.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_resp.c`
- Purpose: Responder/receive execution state machine for SEND/WRITE/READ/ATOMIC/FLUSH requests, including error classification, completions, acknowledgements, and duplicate replay handling.
- Important symbols: `enum resp_states` drives the large loop in `rxe_receiver()`; `check_psn()`, `check_op_seq()`, `check_resource()`, and `check_rkey()` implement protocol validation; `execute()` applies data movement and invalidation; `read_reply()`, `atomic_reply()`, `atomic_write_reply()`, and `process_flush()` handle RDMA side effects; `do_complete()` posts CQEs.
- Dependencies/config: Uses queue helpers, MR/MW lookup and copy helpers, opcode metadata, responder resource tracking, and network ACK transmit helpers.
- Integration role: This is RXE’s protocol executor for incoming requests and retry replay engine for RC duplicate packets.
- Risks/study notes: Error handling mirrors IB transport classes (A/B/C/D/E/J) in software. Responder resource replay is stateful and tied to PSN ranges. `check_rkey()` contains critical length/padding checks, especially for `ATOMIC_WRITE` and segmented writes.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_srq.c`
- Purpose: Shared receive queue validation, creation, resize/limit modification, and cleanup.
- Important symbols: `rxe_srq_chk_init()`/`rxe_srq_chk_attr()` validate limits; `rxe_srq_from_init()` allocates the queue and userspace mmap info; `rxe_srq_from_attr()` performs resize via `rxe_queue_resize()`; `rxe_srq_cleanup()` releases PD and queue.
- Dependencies/config: Builds on queue infrastructure and SRQ-related structures in `rxe_verbs.h`.
- Integration role: Provides the shared-RQ variant consumed by responder code when a QP is attached to an SRQ.
- Risks/study notes: SRQ limit events are consumed by responder-side dequeue logic, not here. Resize response handling comments indicate an awkward UAPI shape.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_task.c`
- Purpose: Generic workqueue-backed task scheduler for RXE requester/responder/completer style loops.
- Important symbols: global `rxe_wq`; `__reserve_if_idle()` manages idle/busy/armed transitions and QP ref acquisition; `do_task()` repeatedly invokes the task function up to `RXE_MAX_ITERATIONS`; `rxe_cleanup_task()`, `rxe_disable_task()`, and `rxe_enable_task()` manage drain and invalidation states; `rxe_sched_task()` queues work when appropriate.
- Dependencies/config: Uses workqueues, QP pool refs, and task state constants from `rxe_task.h`.
- Integration role: Central concurrency primitive for per-QP progress without dedicating one thread per queue pair.
- Risks/study notes: Correctness depends on exact state transitions and paired `rxe_get()/rxe_put()` around scheduled work. Draining waits via `cond_resched()` rather than explicit completions.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_task.h`
- Purpose: Task-state definitions and scheduler API.
- Important symbols: `TASK_STATE_*`, `struct rxe_task`, and lifecycle/scheduling functions.
- Dependencies/config: `struct rxe_task` embeds a `work_struct`, spinlock, backpointer to `struct rxe_qp`, counters, and callback.
- Integration role: Shared by QP send/receive task machinery and any RXE code needing the short-loop workqueue pattern.
- Risks/study notes: Minimal header; semantics are in `rxe_task.c`.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_verbs.c`
- Purpose: RDMA verbs provider implementation for RXE device, port, AH, SRQ, QP, CQ, and MR operations, plus `ib_device_ops` registration.
- Important symbols: Query/modify entry points (`rxe_query_device`, `rxe_query_port`, `rxe_modify_qp`, etc.); resource create/destroy paths that allocate from pools and initialize subordinate queues/tasks; post paths (`rxe_post_send`, `rxe_post_recv`, `rxe_post_srq_recv`); MR registration including ODP path in `rxe_reg_user_mr()`; `rxe_dev_ops` and `rxe_register_device()`.
- Dependencies/config: Ties together essentially every RXE subsystem: pools, queues, QPs, SRQs, CQs, MR code, netdev binding, and user mmap/UAPI helpers. Uses core RDMA registration APIs.
- Integration role: This is the driver-facing API surface exposed to kernel and userspace RDMA consumers.
- Risks/study notes: Many paths rely on two-step pool publication (`rxe_add_to_pool()` then `rxe_finalize()`). User/kernel posting paths differ: kernel send posting validates and enqueues immediately; userspace relies on scheduled protocol processing. Feature exposure in `rxe_dev_ops` must match implemented behaviors.

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_verbs.h`
- Purpose: Core RXE type definitions shared across the implementation.
- Important symbols: Inline helpers like `pkey_match()`, `psn_compare()`, `rkey_is_mw()`, object structs for `rxe_dev`, `rxe_qp`, `rxe_mr`, `rxe_cq`, `rxe_srq`, responder resource structs, access-mask enums, and conversion helpers `to_r*()`.
- Dependencies/config: Pulls in pool/task/counter headers and RDMA core types. Many fields are protocol-state storage referenced across requester/responder/completer code.
- Integration role: This is the internal ABI of the RXE driver.
- Risks/study notes: Several structs embed synchronization-sensitive state directly (`state_lock`, timers, queues, refs). `psn_compare()` uses signed wraparound arithmetic by left-shifting the difference, so readers should understand the PSN comparison convention before modifying it.

## `sources/bpf-next/drivers/infiniband/sw/siw/Kconfig`
- Purpose: Kernel config entry for the software iWARP (`siw`) driver.
- Important symbols/configuration: `config RDMA_SIW` is `tristate`, depends on `INET`, `INFINIBAND`, and `INFINIBAND_VIRT_DMA`, and selects `CRC32` and `NET_CRC32C`.
- Dependencies/config: Help text states SIW implements RDMA over TCP/IP and exposes both kernel and userspace verbs APIs, with user support via `libsiw`.
- Integration role: Build-time enablement for the alternate software RDMA transport in `drivers/infiniband/sw/siw`.
- Risks/study notes: No code here, but the dependency profile shows SIW is TCP/iWARP-oriented rather than UDP/RoCE like RXE.

## `sources/bpf-next/drivers/infiniband/sw/siw/Makefile`
- Purpose: Build manifest for the SIW driver object.
- Important symbols/configuration: `obj-$(CONFIG_RDMA_SIW) += siw.o`; `siw-y` lists component objects: connection management, CQ, main, memory, QP core, TX, RX, and verbs.
- Dependencies/config: Tied directly to `CONFIG_RDMA_SIW`.
- Integration role: Shows SIW is split into transport/control/data-path compilation units.
- Risks/study notes: Useful map for further study; there is no behavioral logic in this file.

## `sources/bpf-next/drivers/infiniband/sw/siw/iwarp.h`
- Purpose: Protocol/ABI header for SIW’s iWARP stack, defining MPA/DDP/RDMAP wire constants, control words, and packed header layouts.
- Important symbols: MPA constants (`MPA_KEY_REQ`, `MPA_RR_FLAG_*`, `struct mpa_rr`); common iWARP control header `struct iwarp_ctrl`; opcode extract/set helpers (`__rdmap_get_opcode`, `__rdmap_set_opcode`); concrete FPDU headers (`iwarp_rdma_write`, `iwarp_rdma_rreq`, `iwarp_send`, `iwarp_terminate`); termination-layer/type/code enums; `union iwarp_hdr`.
- Dependencies/config: Includes RDMA CM private-data limits and byteorder headers. Bitfield layout in `struct iwarp_terminate` is endian-dependent via `__LITTLE_ENDIAN_BITFIELD` / `__BIG_ENDIAN_BITFIELD`.
- Integration role: Shared protocol contract for SIW TX/RX logic and any binary/tooling that interprets iWARP FPDUs.
- Risks/study notes: This file is wire-format critical. Bitfield endianness and mask helpers must stay consistent. Several enums use big-endian immediate constants (`cpu_to_be16/32`) rather than host-order values, so callers must not mix them with plain integers carelessly.
