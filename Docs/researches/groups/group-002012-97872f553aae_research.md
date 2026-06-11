## `sources/bpf-next/drivers/infiniband/ulp/iser/iscsi_iser.c`
- Purpose: top-level iSER initiator transport glue between libiscsi/SCSI and lower iSER RDMA code. It owns module parameters, `iscsi_transport` registration, session/connection lifecycle, task init/xmit/cleanup, and endpoint connect/poll/disconnect entry points.
- Important symbols/configuration: `iscsi_iser_transport`, `iscsi_iser_sht`, global `ig`, `release_wq`, `unbind_iser_conn_mutex`; tunables `debug_level`, `max_lun`, `max_sectors`, `always_register`, `pi_enable`. `iscsi_iser_set()` rejects zero/non-numeric values for size params.
- Dependencies: heavy use of libiscsi/libscsi (`iscsi_conn_*`, `iscsi_session_*`, `iscsi_complete_pdu`, `iscsi_host_*`) plus RDMA-facing helpers declared in `iscsi_iser.h` such as `iser_connect`, `iser_send_command`, `iser_alloc_rx_descriptors`, `iser_check_task_pi_status`.
- Integration role: validates negotiated iSCSI params against iSER constraints (no digests/markers), binds userspace-provided endpoint handles to `iser_conn`, sizes `Scsi_Host` from RDMA device limits, maps task headers for DMA, and forwards completions/errors back into libiscsi via `iscsi_iser_recv()` and `iscsi_conn_failure()`.
- Risks and study notes: teardown races are a major concern; multiple comments note protection via `state_mutex`, `stop_completion`, and `unbind_iser_conn_mutex`, but cleanup still depends on `device` not already being nulled. `iscsi_iser_ep_disconnect()` frees immediately for unbound conns but defers bound-conn release via workqueue. `iser_exit()` forcibly releases leftover conns if `ig.connlist` is non-empty, which is a useful place to study shutdown assumptions.

## `sources/bpf-next/drivers/infiniband/ulp/iser/iscsi_iser.h`
- Purpose: shared internal header for the iSER initiator, defining protocol constants, logging macros, connection/task state enums, descriptor layouts, and cross-file function prototypes.
- Important symbols/configuration: size/queue macros such as `ISER_DEF_MAX_SECTORS`, `ISCSI_ISER_DEF_SG_TABLESIZE`, `ISER_QP_MAX_REQ_DTOS`, `ISER_HEADERS_LEN`, `ISER_RX_PAYLOAD_SIZE`; state enums `iser_conn_state`, `iser_task_status`, `iser_data_dir`; core structs `iser_tx_desc`, `iser_rx_desc`, `iser_conn`, `iscsi_iser_task`, `iser_global`.
- Dependencies: Linux SCSI/libiscsi, `scsi/iser.h` protocol headers, RDMA CM and verbs. Many structs embed RDMA objects directly (`ib_sge`, `ib_reg_wr`, `ib_send_wr`, `ib_cqe`, `ib_mr`), so ABI/layout correctness matters.
- Integration role: establishes the contract across `iscsi_iser.c`, `iser_initiator.c`, `iser_memory.c`, and `iser_verbs.c`; global knobs `iser_pi_enable`, `iser_max_sectors`, `iser_always_reg` are declared here and consumed in multiple files.
- Risks and study notes: descriptor structs are mixed protocol/DMA/control-block storage, so field order and size assumptions are important. `iser_rx_desc` is `__packed` and its pad size is computed from several embedded types; that is worth checking against alignment-sensitive code paths.

## `sources/bpf-next/drivers/infiniband/ulp/iser/iser_initiator.c`
- Purpose: command/data path for the initiator side. It prepares SCSI READ/WRITE commands for RDMA, allocates login/RX buffers, posts receives, sends control PDUs, sends data-out PDUs, and handles CQ completions for login, responses, and send completions.
- Important symbols/configuration: `iser_prepare_read_cmd()`, `iser_prepare_write_cmd()`, `iser_send_command()`, `iser_send_data_out()`, `iser_send_control()`, `iser_alloc_rx_descriptors()`, `iser_login_rsp()`, `iser_task_rsp()`, `iser_task_rdma_init()/finalize()`.
- Dependencies: uses DMA mapping/registration helpers from `iser_memory.c`, send/post helpers from `iser_verbs.c`, and libiscsi task/session state such as `task->imm_count`, `task->unsol_r2t`, `conn->login_task`, `iscsi_itt_to_ctask()`.
- Integration role: translates iSCSI command semantics into iSER wire format by setting `ISER_RSV`/`ISER_WSV`, remote `rkey`/VA fields, immediate data SGEs, and login receive buffer posting. Completion handlers feed PDUs back to `iscsi_iser_recv()` and recycle buffers.
- Risks and study notes: `iser_reg_desc_get_fr()` is used without an obvious empty-pool guard in this file’s callers; correctness depends on pool sizing elsewhere. `iser_check_remote_inv()` ties remote invalidation to task lookup by ITT, so stale/missing task state becomes a connection-failure path. `iser_ctrl_comp()` relies on pointer arithmetic from `desc` back to `struct iscsi_task`, which is fragile but explicitly justified by libiscsi private-data layout.

## `sources/bpf-next/drivers/infiniband/ulp/iser/iser_memory.c`
- Purpose: DMA mapping and memory-registration logic for iSER initiator data/protection buffers, including plain DMA-key use, fast registration, and T10-PI signature MR setup.
- Important symbols/configuration: `iser_dma_map_task_data()`, `iser_dma_unmap_task_data()`, `iser_reg_mem_fastreg()`, `iser_unreg_mem_fastreg()`, `iser_fast_reg_mr()`, `iser_reg_sig_mr()`, `iser_set_sig_attrs()`, `iser_set_prot_checks()`.
- Dependencies: consumes `iscsi_iser_task` buffer metadata, SCSI protection helpers (`scsi_get_prot_op`, `scsi_prot_sg_count`, `t10_pi_ref_tag`), and RDMA MR APIs (`ib_map_mr_sg`, `ib_map_mr_sg_pi`, `ib_check_mr_status`).
- Integration role: chooses between cheap single-SGE DMA-key exposure and explicit MR registration, populates `iser_mem_reg` fields used by send path, and returns fastreg descriptors to the connection pool on completion/cleanup.
- Risks and study notes: `iser_reg_desc_get_fr()` blindly removes the first pool entry; if the pool can be exhausted under error/retry pressure this will fail catastrophically. Signature MRs are special-cased because they must be checked before reuse; that subtlety explains why PI cleanup happens both on normal response checking and on unregistration.

## `sources/bpf-next/drivers/infiniband/ulp/iser/iser_verbs.c`
- Purpose: RDMA CM/verbs control plane for the initiator. It manages shared device resources, connection QP/CQ setup, fastreg pool allocation, CM event handling, endpoint connection establishment, teardown, receive posting, send posting, and PI error reporting.
- Important symbols/configuration: `iser_create_device_ib_res()`, `iser_create_ib_conn_res()`, `iser_device_find_by_ib_device()`, `iser_connect()`, `iser_cma_handler()`, `iser_post_recvl()`, `iser_post_recvm()`, `iser_post_send()`, `iser_check_task_pi_status()`, `iser_err_comp()`.
- Dependencies: RDMA CM (`rdma_create_id`, `rdma_resolve_addr`, `rdma_connect_locked`, `rdma_disconnect`) and verbs pool/QP/MR APIs. Shares global `ig` device/conn lists with `iscsi_iser.c`.
- Integration role: converts resolved CM IDs into reusable `iser_device` instances, sizes QPs from hardware caps, negotiates remote invalidation capability via private data, and completes `up_completion`/`ib_completion` used by higher-level lifecycle code.
- Risks and study notes: there are many state transitions (`INIT`/`PENDING`/`UP`/`TERMINATING`/`DOWN`) guarded by `state_mutex`; study CM callbacks and `iser_conn_terminate()` together because disconnect and device-removal paths intentionally overlap. `iser_connect()` only adds the connection to `ig.connlist` after successful start, so failure cleanup happens via direct `iser_conn_release()`.

## `sources/bpf-next/drivers/infiniband/ulp/isert/Kconfig`
- Purpose: build-time configuration for the iSER target module.
- Important symbols/configuration: `CONFIG_INFINIBAND_ISERT` is tristate, titled “iSCSI Extensions for RDMA (iSER) target support”, and depends on `INET`, `INFINIBAND_ADDR_TRANS`, `TARGET_CORE`, and `ISCSI_TARGET`.
- Integration role and notes: enabling this option builds the target-side transport in `drivers/infiniband/ulp/isert`. Dependency set shows it is tied to the kernel target stack rather than libiscsi initiator code.

## `sources/bpf-next/drivers/infiniband/ulp/isert/Makefile`
- Purpose: make rule for the iSER target.
- Important symbols/configuration: `obj-$(CONFIG_INFINIBAND_ISERT) += ib_isert.o`.
- Integration role and notes: the target implementation is currently a single translation unit (`ib_isert.c`), so most internal organization is done with static functions and the companion header rather than multiple objects.

## `sources/bpf-next/drivers/infiniband/ulp/isert/ib_isert.c`
- Purpose: iSER target transport implementation for LIO/`iscsit`. It handles listener setup, RDMA accept/connect/disconnect, login negotiation, RX/TX buffer management, iSCSI opcode dispatch, RDMA READ/WRITE data movement, response generation, statistics-neutral cleanup, and transport registration.
- Important symbols/configuration: module params `debug_level` and `sg_tablesize`; transport vtable `iser_target_transport`; lifecycle helpers `isert_setup_np()`, `isert_accept_np()`, `isert_wait_conn()`, `isert_free_conn()`; data path helpers `isert_rx_opcode()`, `isert_put_response()`, `isert_put_datain()`, `isert_get_dataout()`, `isert_rdma_rw_ctx_post()`.
- Dependencies: deep coupling with target core and `iscsit` (`iscsit_setup_scsi_cmd`, `iscsit_process_scsi_cmd`, `target_execute_cmd`, `transport_generic_free_cmd`, `iscsit_register_transport`) plus RDMA CM, CQ pool, and `rdma_rw_ctx` helpers.
- Integration role: this is the target-side counterpart to iSER initiator code, translating received iSER/iSCSI PDUs into `iscsit_cmd` state machines and using RDMA READ/WRITE to move payloads directly between initiator memory and target scatterlists. Login handling uses dedicated buffers, then full-feature phase switches to a posted receive ring.
- Risks and study notes: state handling is complex (`INIT`, `UP`, `BOUND`, `FULL_FEATURE`, `TERMINATING`, `DOWN`) and spread across CM callbacks, login path, and LIO teardown hooks. Several comments mark unsupported or fragile cases, especially unsolicited non-page-aligned data-out and missing retries for failed `isert_put_response()`. Device removal is special: the CM callback waits on `rem_wait`, frees after state goes `DOWN`, and may bypass normal kref freeing.

## `sources/bpf-next/drivers/infiniband/ulp/isert/ib_isert.h`
- Purpose: private header for the iSER target, defining constants, descriptor structs, inline buffer-layout helpers, connection/device/NP structures, and command-private state.
- Important symbols/configuration: queue/size macros `ISER_HEADERS_LEN`, `ISER_RX_PAYLOAD_SIZE`, `ISERT_QP_MAX_REQ_DTOS`, `ISER_RX_SIZE`, SG table bounds; enums `isert_desc_type`, `iser_conn_state`; structs `iser_rx_desc`, `iser_tx_desc`, `isert_cmd`, `isert_conn`, `isert_device`, `isert_np`.
- Dependencies: RDMA CM/verbs, `rdma/rw.h`, and `scsi/iser.h`. Inline helpers like `isert_get_iser_hdr()` and `isert_get_data()` encode the receive-buffer alignment contract.
- Integration role: supports `ib_isert.c` by storing per-command RDMA context (`rdma_rw_ctx`), TX descriptor, and login/RX ring metadata. `send_wr` is embedded in `iser_tx_desc`, enabling direct chaining or send-with-invalidate decisions later.
- Risks and study notes: receive buffer layout depends on 512-byte alignment (`PTR_ALIGN(..., 512)` and `WARN_ON((uintptr_t)data & 511)`), so any change to `ISER_RX_SIZE` or header packing would need careful review.

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/Kconfig`
- Purpose: configuration entries for the RTRS RDMA transport core plus client/server modules.
- Important symbols/configuration: `CONFIG_INFINIBAND_RTRS` is an internal tristate dependency hub; `CONFIG_INFINIBAND_RTRS_CLIENT` and `CONFIG_INFINIBAND_RTRS_SERVER` each depend on `INFINIBAND_ADDR_TRANS` and `select INFINIBAND_RTRS`.
- Integration role and notes: help text positions RTRS as a reliable RDMA transport base layer with multipathing, separate from iSCSI/iSER. The split indicates shared core plus role-specific modules.

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/Makefile`
- Purpose: build rules for RTRS core/client/server objects and trace compilation flags.
- Important symbols/configuration: `rtrs-client-y`, `rtrs-server-y`, `rtrs-core-y`; both `rtrs-clt-trace.o` and `rtrs-srv-trace.o` add `-I$(src)` for local trace header inclusion; objects are tied to `CONFIG_INFINIBAND_RTRS*`.
- Integration role and notes: tracepoint objects are built as part of client/server aggregates, while shared logic lives in `rtrs-core.o`. The explicit local include path is needed for generated trace include mechanics.

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-clt-stats.c`
- Purpose: per-client-path statistics accounting and sysfs stringification/reset helpers for RTRS client.
- Important symbols/configuration: `rtrs_clt_update_wc_stats()`, `rtrs_clt_update_all_stats()`, `rtrs_clt_inc_failover_cnt()`, `rtrs_clt_stats_rdma_to_str()`, `rtrs_clt_reset_*()`, `rtrs_clt_init_stats()`.
- Dependencies: relies on `struct rtrs_clt_stats` / `rtrs_clt_stats_pcpu` from `rtrs-clt.h`, per-CPU APIs, `sysfs_emit*`, and request metadata (`usr_len`, `data_len`, `mp_policy`).
- Integration role: feeds sysfs-visible counters for RDMA bytes/op counts, CPU migration behavior, reconnect counts, and inflight request tracking. `MP_POLICY_MIN_INFLIGHT` requests increment a global inflight atomic.
- Risks and study notes: `rtrs_clt_update_wc_stats()` mixes `raw_smp_processor_id()`, `get_cpu_ptr()`, and per-CPU stats updates; it is optimized for fast-path accounting but worth reviewing for exact preemption assumptions. Reset helpers zero stats only when `enable` is true and otherwise return `-EINVAL`, matching expected sysfs “echo 1” semantics.

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-clt-sysfs.c`
- Purpose: sysfs surface for RTRS client session/path management and stats objects.
- Important symbols/configuration: device attrs `max_reconnect_attempts`, `mpath_policy`, `add_path`; per-path kobject attrs `state`, `reconnect`, `disconnect`, `remove_path`, `hca_name`, `hca_port`, `src_addr`, `dst_addr`, `cur_latency`; stats groups generated through `STAT_ATTR(...)`.
- Dependencies: uses RTRS helpers from `rtrs-pri.h`, `rtrs-clt.h`, `rtrs-log.h`; depends on path/session objects owning kobjects and stats structures; address parsing/formatting uses `rtrs_addr_to_sockaddr()`, `rtrs_addr_to_str()`, `sockaddr_to_str()`.
- Integration role: allows runtime policy changes and path lifecycle actions from userspace, and wires path/stats lifetime to kobject release callbacks (`free_path`, `free_percpu`, `kfree`).
- Risks and study notes: path/stat kobject creation is multi-step and carefully unwound on failure; review `rtrs_clt_create_path_files()` and `rtrs_clt_destroy_path_files()` together. `mpath_policy_store()` accepts both numeric and string aliases, with manual newline trimming to distinguish short forms.

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-clt-trace.c`
- Purpose: tracepoint instantiation unit for RTRS client trace events.
- Important symbols/configuration: defines `CREATE_TRACE_POINTS` and includes `rtrs-clt-trace.h` last so helper types/macros from `rtrs.h` and `rtrs-clt.h` are visible.
- Integration role and notes: standard Linux tracepoint pattern; actual event schema lives in the header, while this file emits the tracepoint definitions into one object file.

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-clt-trace.h`
- Purpose: tracepoint declarations for RTRS client connection/path state transitions.
- Important symbols/configuration: `TRACE_SYSTEM rtrs_clt`; enums for client path states (`RTRS_CLT_CONNECTING` through `RTRS_CLT_DEAD`); event class `rtrs_clt_conn_class`; concrete events `rtrs_clt_reconnect_work`, `rtrs_clt_close_conns`, `rtrs_rdma_error_recovery`.
- Dependencies: Linux tracepoint framework and visible definitions of `struct rtrs_clt_path` / `struct rtrs_clt_sess`. `TP_fast_assign` reads reconnect counters and `kobject_name(&clt_path->kobj)`.
- Integration role: provides structured observability for reconnect/close/error-recovery flows, exposing state, attempt counters, and session name.
- Risks and study notes: `memcpy(__entry->sessname, kobject_name(...), NAME_MAX)` copies a fixed size without explicit terminator logic in this file; correctness depends on source naming behavior and buffer contents.
