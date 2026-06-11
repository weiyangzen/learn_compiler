## `sources/bpf-next/fs/smb/smbdirect/accept.c`
- Purpose: server-side SMB Direct accept path, covering RDMA `CONNECT_REQUEST`, initial queue/mempool setup, SMB Direct negotiate request parsing, and transition from listener-pending socket to usable connected socket.
- Important symbols/configuration: `smbdirect_accept_connect_request()`, `smbdirect_accept_init_params()`, `smbdirect_accept_negotiate_recv_done()/..._work()`, `smbdirect_accept_negotiate_finish()`, `smbdirect_socket_accept()`. State gates use `SMBDIRECT_SOCKET_*` and `SMBDIRECT_EXPECT_*`; keepalive/timers switch from negotiate timeout to normal keepalive interval.
- Dependencies: RDMA CM/verbs (`rdma_accept`, CQ callbacks, DMA sync/map), local helpers from `connection.c` and `socket.c`, SMB status codes from `smb2status.h`, wire structs from `pdu.h`.
- Integration role: this is the server mirror of `connect.c`. It creates the QP/pools, posts the first receive for `smbdirect_negotiate_req`, handles early receive-before-`ESTABLISHED` races, validates peer negotiation values, and either queues the child socket on the listener’s ready list or sends the negotiate response immediately for non-listener cases.
- Risks: heavy dependence on exact state sequencing and workqueue ordering; several cleanup paths intentionally rely on `ib_drain_qp()` completing CQ callbacks to release `recv_io`; the code briefly reads `recv_io->packet` after returning the buffer to the free list, relying on refill not reusing it before later repost.
- Study notes: track the accept lifecycle as `LISTENING -> CONNECT_REQUEST -> RDMA_CONNECT_RUNNING -> NEGOTIATE_* -> CONNECTED`; the listener defers credit-granting until `smbdirect_socket_accept()` so userspace/kernel caller receives a logically connected socket only after explicit accept.

## `sources/bpf-next/fs/smb/smbdirect/connect.c`
- Purpose: client-side SMB Direct connection state machine from address resolution through RDMA connect and SMB Direct negotiate request/response exchange.
- Important symbols/configuration: `smbdirect_connect()`, `smbdirect_connect_resolve_addr()`, `smbdirect_connect_rdma_connect()`, `smbdirect_connect_negotiate_start()`, `smbdirect_connect_negotiate_recv_work()`, `smbdirect_connect_sync()`. Uses per-phase timeouts from `smbdirect_socket_parameters`.
- Dependencies: RDMA CM address/route/connect APIs, queue/mempool helpers from `connection.c`, SMB status constants, wire structs from `pdu.h`.
- Integration role: drives the client half of the same protocol implemented in `accept.c`. After `RDMA_CM_EVENT_ESTABLISHED`, it normalizes iWARP vs non-iWARP resource reporting, negotiates RDMA depths, sends `smbdirect_negotiate_req`, validates `smbdirect_negotiate_resp`, creates the MR pool, and finally hands off to `smbdirect_connection_negotiation_done()`.
- Risks: asynchronous state transitions are strict and unexpected events force disconnect; `post_recv_io` success intentionally transfers cleanup responsibility to disconnect paths; negotiation validation is defensive but any mismatch ends in teardown rather than downgrade/retry.
- Study notes: compare its negotiate validation rules with `accept.c`; the client adjusts local `max_recv_size`, `max_send_size`, `max_read_write_size`, and granted credits based on the peer’s response.

## `sources/bpf-next/fs/smb/smbdirect/connection.c`
- Purpose: shared connection runtime for QP/CQ setup, buffer pools, send/receive credit management, reassembly, keepalive, data transfer send/recv, and iov_iter-to-SGE mapping.
- Important symbols/configuration: `smbdirect_connection_create_qp()`, `..._create_mem_pools()`, `..._post_send_wr()`, `..._recv_io_done()`, `..._recvmsg()`, `..._send_iter()`, `..._grant_recv_credits()`, `..._idle_timer_work()`, `smbdirect_map_sges_from_iter()`. QP sizing derives from `send_credit_target`, `recv_credit_max`, RDMA context count, and device limits.
- Dependencies: RDMA CM/verbs, DMA mapping, waitqueues/workqueues, `folio_queue` iterator support, `socket.h` state and structs, negotiated PDU layout from `pdu.h`.
- Integration role: this is the transport core used by both connect and accept paths once a socket exists. It translates negotiated protocol parameters into concrete QP, pool, and credit behavior and provides the steady-state data plane after negotiation.
- Risks: concurrency is dense: free lists, reassembly queues, pending send counts, and credit counters interact across CQ callbacks and workqueues; several lockless reads rely on `virt_wmb()/virt_rmb()` ordering; receive parsing and reassembly are fragile around partial packets and queue bookkeeping.
- Study notes: the credit model has three send-side counters (`bcredits`, `lcredits`, peer `credits`) plus receive-side `target/available/count`; keepalive piggybacks on empty `smbdirect_data_transfer` messages with `SMBDIRECT_FLAG_RESPONSE_REQUESTED`.

## `sources/bpf-next/fs/smb/smbdirect/debug.c`
- Purpose: exports a legacy debug/proc-style connection dump for SMB Direct state.
- Important symbols/configuration: `smbdirect_connection_legacy_debug_proc_show()`. Reports negotiated sizes, credit counts, MR state, queue depth, and a few cumulative statistics.
- Dependencies: `seq_file`, `smbdirect_socket`, atomic counters, logging/status helpers from headers.
- Integration role: read-only observability hook for higher SMB layers or proc/debug plumbing outside this subset.
- Risks: output mixes live atomic reads and unlocked plain fields, so snapshots are informational rather than strictly consistent.
- Study notes: useful fields for troubleshooting are `transport status`, `send_credits`, `receive_credits`, `reassembly_data_length`, and MR ready/used counts.

## `sources/bpf-next/fs/smb/smbdirect/devices.c`
- Purpose: module-level RDMA device discovery and netdev-to-RDMA-capability classification.
- Important symbols/configuration: `smbdirect_ib_client_add/remove/rename`, `smbdirect_netdev_rdma_capable_node_type()`, `smbdirect_devices_init()/exit()`. Capability gating is centered on `smbdirect_frwr_is_supported()`.
- Dependencies: IB client registration, device/port protocol helpers, `net_device` relationships, global device list in `smbdirect_globals`.
- Integration role: tracks RDMA-capable devices so SMB layers can query whether a network device can support SMB Direct and what node type it maps to.
- Risks: device list is maintained under rwlock and stores raw `ib_device *`; correctness depends on IB client callbacks and lookup helpers remaining in sync with device lifetime. VLAN/bridge probing checks only lower devices one level down.
- Study notes: the node-type policy is intentionally narrow: only IB/ROCE (`RDMA_NODE_IB_CA`) and iWARP (`RDMA_NODE_RNIC`) with FRWR support are considered usable.

## `sources/bpf-next/fs/smb/smbdirect/internal.h`
- Purpose: internal subsystem header exposing global state, cross-file prototypes, cleanup macros, and shared includes.
- Important symbols/configuration: `struct smbdirect_module_state`, `smbdirect_globals`, cleanup wrappers `smbdirect_socket_schedule_cleanup*()`, and prototypes for socket/connection/device entry points.
- Dependencies: public UAPI-ish `linux/smbdirect.h`, local `pdu.h` and `socket.h`, Linux mutex/workqueue infrastructure.
- Integration role: binds the subsystem together: module-global workqueues/device list live here, and nearly every `.c` file includes it.
- Risks: cleanup helpers are macro-heavy and hide status forcing/logging side effects; callers must understand they may queue asynchronous teardown.
- Study notes: read this after `socket.h`; it shows which functions are the real subsystem surface versus private per-file helpers.

## `sources/bpf-next/fs/smb/smbdirect/listen.c`
- Purpose: server listen socket setup and RDMA `CONNECT_REQUEST` handling, including backlog enforcement and child socket creation.
- Important symbols/configuration: `smbdirect_socket_listen()`, `smbdirect_listen_rdma_event_handler()`, `smbdirect_listen_connect_request()`, placeholder `smbdirect_new_rdma_event_handler()`.
- Dependencies: RDMA listen/connect-request flow, device capability checks via `smbdirect_frwr_is_supported()`, child socket construction from `socket.c`, accept-side negotiation from `accept.c`.
- Integration role: receives new RDMA connection requests on a listening `smbdirect_socket`, validates transport type/policy, enqueues child sockets on the listener’s pending list, and starts server-side negotiation.
- Risks: backlog accounting is done from live `pending` and `ready` list lengths and may race under load; failure paths detach `new_id` ownership carefully, so misuse could leak or double-destroy child IDs.
- Study notes: `CONNECT_REQUEST` immediately switches `new_id->event_handler` away from the listener to avoid accidental reuse before a real child socket owns it.

## `sources/bpf-next/fs/smb/smbdirect/main.c`
- Purpose: module init/exit and global workqueue provisioning.
- Important symbols/configuration: `smbdirect_module_init()`, `smbdirect_module_exit()`, `smbdirect_globals`. Workqueues are split by role: `accept`, `connect`, `idle`, `refill`, `immediate`, `cleanup`.
- Dependencies: Linux module API, workqueue API, `smbdirect_devices_init()/exit()`.
- Integration role: establishes the execution environment every socket instance inherits through `smbdirect_socket_init()`.
- Risks: init/exit order matters because sockets borrow pointers to global workqueues; cleanup queue is `WQ_MEM_RECLAIM|WQ_HIGHPRI`, reflecting how teardown must still progress under pressure.
- Study notes: the workqueue split explains many later `queue_work()` choices in socket/connection code.

## `sources/bpf-next/fs/smb/smbdirect/mr.c`
- Purpose: client-side fast memory registration lifecycle for SMB Direct RDMA read/write buffers.
- Important symbols/configuration: `smbdirect_connection_create_mr_list()`, `smbdirect_connection_register_mr_io()`, `smbdirect_mr_io_fill_buffer_descriptor()`, `smbdirect_connection_deregister_mr_io()`. MR count is `responder_resources * 2`; MR type comes from negotiated/device-selected `sc->mr_io.type`.
- Dependencies: IB MR APIs (`ib_alloc_mr`, `ib_map_mr_sg`, `IB_WR_REG_MR`, `IB_WR_LOCAL_INV`), scatterlists, krefs, mutexes, socket cleanup on failure.
- Integration role: turns local buffers into remote-accessible descriptors for upper SMB read/write commands, then recovers or destroys registrations safely.
- Risks: state machine is subtle (`READY -> REGISTERED -> INVALIDATED/ERROR/DISABLED`), and lifetime spans both connection ownership and active registration ownership through `kref`; local invalidation path sleeps and re-locks.
- Study notes: this code is distinct from `rw.c`; `mr.c` prepares descriptors for peer-initiated RDMA, while `rw.c` performs local RDMA operations against peer-provided descriptors.

## `sources/bpf-next/fs/smb/smbdirect/pdu.h`
- Purpose: on-wire SMB Direct protocol constants and packed message layouts visible in this subset.
- Important symbols/configuration: `SMBDIRECT_V1`, `SMBDIRECT_MIN_RECEIVE_SIZE`, `SMBDIRECT_MIN_FRAGMENTED_SIZE`, `struct smbdirect_negotiate_req`, `..._resp`, `struct smbdirect_data_transfer`, and `SMBDIRECT_FLAG_RESPONSE_REQUESTED`.
- Dependencies: endian integer types and consumers in connect/accept/connection paths.
- Integration role: protocol contract for negotiation and data messages; all parsing and serialization elsewhere is built around these packed structs.
- Risks: packed structs and explicit endian conversions must remain consistent with spec and DMA buffer layout; `data_offset`/`data_length` validation in `connection.c` is critical because payload follows inline.
- Study notes: `SMBDIRECT_DATA_MIN_HDR_SIZE` and `SMBDIRECT_DATA_OFFSET` document the fixed header geometry even though code often uses `offsetof()`/literal `24`.

## `sources/bpf-next/fs/smb/smbdirect/rw.c`
- Purpose: executes RDMA read/write operations against peer-provided SMB Direct buffer descriptors.
- Important symbols/configuration: `smbdirect_connection_rdma_xmit()`, `smbdirect_connection_calc_rw_credits()`, `smbdirect_connection_rdma_get_sg_list()`, completion handlers for read/write CQEs. Credit consumption uses `sc->rw_io.credits`.
- Dependencies: `rdma_rw_ctx` helpers, scatterlist construction, descriptor format `smbdirect_buffer_descriptor_v1` from external headers, socket credit wait helper.
- Integration role: data-plane helper for upper SMB commands that choose direct RDMA transfer instead of ordinary `smbdirect_data_transfer` payload sends.
- Risks: `buf_len` is destructively adjusted while iterating descriptors and later logged, so traces may show truncated residual length rather than original length; partial descriptor trimming mutates caller-visible descriptor lengths; failure cleanup must unwind chained `rdma_rw_ctx` allocations and credits.
- Study notes: this path is server/client neutral at the transport level; direction is controlled by `is_read`, which maps to DMA direction and remote READ vs WRITE semantics.

## `sources/bpf-next/fs/smb/smbdirect/socket.c`
- Purpose: socket object construction, parameter/logging setup, cleanup scheduling, disconnect/destroy orchestration, bind/shutdown, and reference-counted lifetime management.
- Important symbols/configuration: `smbdirect_socket_init_new()`, `..._create_kern()`, `..._create_accepting()`, `smbdirect_socket_set_initial_parameters()`, `__smbdirect_socket_schedule_cleanup()`, `smbdirect_socket_cleanup_work()`, `smbdirect_socket_destroy_sync()`, `smbdirect_socket_wait_for_credits()`.
- Dependencies: RDMA CM ID creation/bind/disconnect/destruction, workqueue disabling helpers, mempool/QP/MR cleanup helpers, logging hooks from `socket.h`.
- Integration role: owns the top-level socket lifecycle and is the central error-path coordinator used by almost every other file.
- Risks: cleanup is deliberately two-stage and asynchronous; correctness depends on disabling work before requeue, holding the RDMA handler lock around disconnect, and converting intermediate statuses into terminal failed/disconnected states. Listener teardown recursively schedules cleanup for children.
- Study notes: the `disconnect` and `destroy` krefs separate transport shutdown from backing-memory ownership; `smbdirect_socket_release()` triggers both layers.

## `sources/bpf-next/fs/smb/smbdirect/socket.h`
- Purpose: core internal data model for SMB Direct sockets, work items, credits, MR/RW helpers, logging, status enums, and inline utilities/macros.
- Important symbols/configuration: `enum smbdirect_socket_status`, `struct smbdirect_socket`, `struct smbdirect_send_io`, `struct smbdirect_recv_io`, `struct smbdirect_mr_io`, `struct smbdirect_rw_io`, `smbdirect_socket_init()`, `SMBDIRECT_CHECK_STATUS_*`, `SMBDIRECT_RDMA_CM_RETRY`, `SMBDIRECT_RDMA_CM_RNR_RETRY`.
- Dependencies: waitqueues, workqueues, krefs, mempool, RDMA RW API, and public `linux/smbdirect.h`.
- Integration role: this header defines nearly all subsystem state and the invariants other files manipulate.
- Risks: many fields are shared across CQ callbacks, workqueues, and synchronous callers; the header-level macros embed logging and side effects, so misusing them changes control flow. `smbdirect_socket_init()` aggressively disables default work items to catch accidental execution.
- Study notes: understanding this struct layout is prerequisite for reading any `.c` file; pay special attention to the three independent subsystems inside it: connection/keepalive, send/recv crediting, and MR/RDMA-read-write support.

## `sources/bpf-next/fs/splice.c`
- Purpose: generic kernel splice/vmsplice/tee implementation for pipes, files, and sockets; unrelated to SMB Direct except that SMB Direct code may consume kernel iterator/pipe primitives elsewhere.
- Important symbols/configuration: `splice_to_pipe()`, `copy_splice_read()`, `__splice_from_pipe()`, `iter_file_splice_write()`, `splice_to_socket()`, `do_splice()`, `vmsplice()`, `tee()`, and pipe buffer ops like `page_cache_pipe_buf_ops`, `default_pipe_buf_ops`, `nosteal_pipe_buf_ops`.
- Dependencies: VFS, pipe infrastructure, page cache/folios, sockets, iov_iter, syscalls, fsnotify, security hooks.
- Integration role: provides the generic zero-copy or low-copy data plumbing between kernel objects; within this manifest it mainly matters as a reference for how iterators, pipe buffers, and page ownership rules are handled in core kernel code.
- Risks: lock ordering between two pipes is manually handled to avoid ABBA deadlocks; partial-progress semantics are subtle across blocking/nonblocking, signals, and EOF; pipe-buffer steal/get/release rules are easy to violate in filesystem or socket backends.
- Study notes: useful comparison points for SMB Direct are the iterator handling patterns, page/folio ownership rules, and careful wakeup logic around pipe reader/writer wait queues.
