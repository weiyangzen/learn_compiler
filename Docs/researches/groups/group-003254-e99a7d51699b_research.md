## `sources/bpf-next/drivers/scsi/qedf/qedf.h`
Defines the driver’s core ABI-facing types, limits, state flags, and cross-file entry points for the QLogic FCoE offload path. It is the central contract between queueing, ELS/TMF handling, LL2/FIP plumbing, debug surfaces, and firmware task setup.

- Important symbols: `struct qedf_ctx` is the adapter-global state; `struct qedf_rport` is the offloaded remote port/session; `struct qedf_ioreq` is the per-exchange/task object with refcount, timers, callback slots, task context pointers, and recovery flags; `struct qedf_cmd_mgr` owns the 2048-entry task pool (`FCOE_PARAMS_NUM_TASKS`).
- Configuration/limits: queue/task sizing is hard-coded via `NUM_TASKS_PER_CONNECTION`, `NUM_RW_TASKS_PER_CONNECTION`, `GBL_RSVD_TASKS`, `QEDF_MAX_BDS_PER_CMD`, `QEDF_PAGE_SIZE`, `QEDF_ABORT_TIMEOUT`, `QEDF_TM_TIMEOUT`, and `QEDF_CLEANUP_TIMEOUT`. Debug defaults come from `QEDF_DEFAULT_LOG_MASK`.
- Dependencies: tightly coupled to libfc/libfcoe (`fc_lport`, `fc_rport`, `fc_frame`, FIP/FC headers), SCSI midlayer (`scsi_cmnd`, TCQ), and QED firmware/LL2 interfaces (`qed_if.h`, `qed_fcoe_if.h`, `qed_ll2_if.h`, `drv_fcoe_fw_funcs.h`, `qedf_hsi.h`).
- Integration role: all implementation files consume these structs/flags/macros; the external prototypes show the major driver subsystems: queuecommand, ABTS/cleanup/TMF, ELS/REC/SRR/RRQ, FIP LL2 I/O, CQE dispatch, sysfs, and debug hooks.
- Risks: many state flags are numeric `#define`s rather than enums; there is a dense mix of atomic state, bit flags, completions, and delayed work across shared objects, so lifetime mistakes are a primary hazard. `struct qedf_ioreq` is reused heavily and depends on consistent flag/reset discipline.
- Study notes: trace `qedf_ioreq` lifecycle first, then `qedf_rport` queue fields (`free_sqes`, SQ indices, flags), then `qedf_ctx` workqueues/timers/BDQ/debug members.

## `sources/bpf-next/drivers/scsi/qedf/qedf_attr.c`
Implements host sysfs attributes and per-host binary sysfs exposure for GRC dump capture/readout. It also handles vport-to-base-port indirection where attributes must operate on the physical/base adapter.

- Important symbols: `qedf_is_vport()`, `qedf_get_base_qedf()`, read-only attributes `fcoe_mac` and `fka_period`, `qedf_capture_grc_dump()`, and binary sysfs handlers for `grcdump`.
- Dependencies: uses libfc/libfcoe host objects (`fc_lport`, `vport_to_shost`, `fc_fcoe_set_mac`), debug helpers from `qedf_dbg.*`, and QED common ops through `qed_ops`.
- Integration role: exposes driver/firmware state to userspace and emits a uevent after successful GRC capture via `qedf_uevent_emit()`. `qedf_create_sysfs_ctx_attr()` and `qedf_remove_sysfs_ctx_attr()` are the attach/detach hooks used elsewhere.
- Risks: `qedf_sysfs_write_grcdump()` writes `buf[1] = 0` directly into the sysfs write buffer and only handles single-character commands safely; that is a fragile parsing pattern. Clearing a dump does `memset(qedf->grcdump, 0, qedf->grcdump_size)` without checking `grcdump` non-NULL.
- Study notes: the vport path matters because only the base PF should own the actual GRC dump buffer/capture flag.

## `sources/bpf-next/drivers/scsi/qedf/qedf_dbg.c`
Provides logging wrappers, GRC dump buffer helpers, uevent emission, and generic sysfs bin-file registration/removal.

- Important symbols: `qedf_dbg_err/warn/notice/info`, `qedf_alloc_grc_dump_buf()`, `qedf_free_grc_dump_buf()`, `qedf_get_grc_dump()`, `qedf_uevent_emit()`, `qedf_create_sysfs_attr()`, `qedf_remove_sysfs_attr()`.
- Dependencies: kernel printk/`va_format`, `vzalloc`/`vfree`, sysfs bin-file APIs, and QED common debug callback `common->dbg_all_data`.
- Integration role: shared utility layer for `qedf_attr.c` and debug surfaces; the log helpers honor the global `qedf_debug` mask for non-error severities.
- Risks: `qedf_get_grc_dump()` ignores `grcsize` and only validates `*buf`, so caller must provision correct buffer length elsewhere. `qedf_uevent_emit()` may emit an empty environment string for unknown codes.
- Study notes: the log format includes PCI device name and `host_no`, which helps correlate multi-host traces.

## `sources/bpf-next/drivers/scsi/qedf/qedf_dbg.h`
Declares debug/logging interfaces, debug masks, debugfs/sysfs support structs, and optional debugfs entry helpers.

- Important symbols: log-mask bitfield definitions (`QEDF_LOG_*`), `struct qedf_dbg_ctx`, `QEDF_ERR/WARN/NOTICE/INFO` macros, `struct sysfs_bin_attrs`, `struct qedf_debugfs_ops`, and debugfs file-op macros `qedf_dbg_fileops` / `_seq`.
- Dependencies: kernel core headers, PCI, SCSI transport, filesystem types, and QED common interfaces.
- Integration role: central header for all driver logging/debug plumbing. `qedf_dbg_ctx` is embedded in `struct qedf_ctx`, which lets any subsystem log with host/device context.
- Risks: `QEDF_TRACK_CMD_LIST` overlaps `QEDF_TRACK_TID` range semantically and relies on comments rather than strong typing; debug masks are plain integers with no compile-time guardrails.
- Study notes: this file is a map for what debug surfaces exist even when implementations are elsewhere; pairing it with `qedf_debugfs.c` clarifies the operator-facing diagnostics.

## `sources/bpf-next/drivers/scsi/qedf/qedf_debugfs.c`
Implements optional debugfs nodes for per-host runtime inspection and tuning: completion counts, debug mask, stop-I/O knob, I/O trace dump, driver stats, and firmware offload stats.

- Important symbols: global `qedf_dbg_root`, `qedf_dbg_host_init/exit`, `qedf_dbg_init/exit`, `qedf_debugfs_ops[]`, `qedf_dbg_fops[]`, and the handlers for `fp_int`, `debug`, `stop_io_on_error`, `io_trace`, `driver_stats`, `clear_stats`, `offload_stats`.
- Dependencies: debugfs, seq_file, per-CPU declarations, firmware stats via `qed_ops->get_stats()`, and many fields from `struct qedf_ctx` / `struct qedf_rport`.
- Integration role: operator/debug interface for live driver state, queue pressure, FIP/rport state, internal tracing, and firmware counters. `driver_stats` bridges libfc-visible state and driver-maintained counters.
- Risks: `qedf_dbg_host_init()` walks `dops`/`fops` in lockstep and assumes both arrays stay aligned. Several reads format directly from mutable arrays/state; locking is used for I/O trace but not for many summary counters, so output is best-effort. `qedf_dbg_stop_io_on_error_cmd_write()` reads fixed 6 bytes and compares string prefixes, which is permissive and brittle.
- Study notes: `driver_stats` is especially useful for understanding runtime relationships: FIP state, selected FCF, free I/O requests, SGE-path counts, and offloaded ports.

## `sources/bpf-next/drivers/scsi/qedf/qedf_els.c`
Implements ELS and sequence-recovery flows on top of the driver’s “middle path” task mechanism: generic ELS send/completion, RRQ, ADISC, REC, SRR, sequence cleanup, and forced rport restart on timeout/reset scenarios.

- Important symbols: `qedf_initiate_els()`, `qedf_process_els_compl()`, `qedf_send_rrq()`, `qedf_send_adisc()`, `qedf_send_rec()`, `qedf_restart_rport()`, `qedf_process_seq_cleanup_compl()`, plus callback helpers `qedf_rrq_compl`, `qedf_l2_els_compl`, `qedf_srr_compl`, `qedf_rec_compl`.
- Dependencies: libfc/libfcoe ELS structures and exchange helpers (`fc_frame_alloc`, `fc_exch_recv`, `fc_rport_logoff/login/create`), command-manager allocation/release from `qedf_io.c`, and firmware task initializers via `qedf_init_mp_task()`.
- Integration role: this is the driver’s recovery/control-plane engine for offloaded sessions. It translates firmware-delivered middle-path responses back into libfc frames and decides when to recover, requeue, abort, or restart a remote port.
- Risks: lifetime management is intricate: callbacks own heap-allocated `qedf_els_cb_arg`, original I/O refs are transferred across REC/SRR/RRQ flows, and timeout paths sometimes invoke callbacks directly instead of via completion handlers. `qedf_requeue_io_req()` always returns `false`, so callers cannot observe success from the return value. Some recovery branches depend on `orig_io_req->task` fields still being valid.
- Study notes: follow the tape-device recovery path in order: warning CQE -> `qedf_send_rec()` -> REC response decides between requeue, sequence cleanup, or SRR -> possible ABTS fallback. That is the most complex control flow in this subset.

## `sources/bpf-next/drivers/scsi/qedf/qedf_fip.c`
Handles LL2-based FIP send/receive duties not fully delegated to libfcoe, notably VLAN discovery/request handling and Clear Virtual Link processing.

- Important symbols: `qedf_fcoe_send_vlan_req()`, `qedf_fip_send()`, `qedf_fip_recv()`, helper `qedf_fcoe_process_vlan_resp()`, and `qedf_get_src_mac()`.
- Dependencies: Ethernet/VLAN headers, libfcoe FIP structures and controller receive path, LL2 transmit via `qed_ops->ll2->start_xmit`, and driver VLAN/link state in `struct qedf_ctx`.
- Integration role: bridges between firmware LL2 transport and libfcoe control-plane logic. VLAN responses are handled locally to update `qedf->vlan_id` and wake link-up waiters; most other FIP frames are passed upward to `fcoe_ctlr_recv()`.
- Risks: parsing uses raw offsets (`2 * ETH_ALEN + 2`) into SKB data and assumes frame layout. CVL reset logic is descriptor-driven and permissive by default on fabric-ID validity, so malformed/partial descriptors could affect behavior if upstream validation is weak.
- Study notes: `qedf_fip_send()` forcibly tags outgoing non-offload FIP traffic with the currently stored VLAN; that is a key integration detail with discovery/offload state.

## `sources/bpf-next/drivers/scsi/qedf/qedf_hsi.h`
Defines the firmware/driver shared interface subset used by this driver: CQE layouts, response/error/warning payloads, command queue element structures, task states, and protocol-specific enums.

- Important symbols: `struct fcoe_cqe` and `union fcoe_cqe_info`, CQE subtype structs (`fcoe_cqe_rsp_info`, `fcoe_err_report_entry`, `fcoe_cqe_midpath_info`, `fcoe_unsolic_info`, `fcoe_warning_report_entry`, `fcoe_abts_info`), enums `fcoe_cqe_type`, `fcoe_fp_error_warning_code`, `fcoe_task_tx_state`.
- Dependencies: QED common/storage/FCoE headers for shared low-level types like `scsi_bd`, `regpair`, and task context structures.
- Integration role: consumed heavily by `qedf_io.c` and `qedf_els.c` to decode firmware completions, extract payload sizes/IDs/bitmaps, and initialize task/control structures correctly.
- Risks: this is binary-layout-critical code; field ordering, endianness annotations, and bit-mask definitions must match firmware exactly. Several comments show typos/informal wording, so code readers should trust structure layout more than prose.
- Study notes: understanding `fcoe_cqe_type` and the error/warning bitmap enum is essential before reading CQE dispatch and REC/SRR recovery logic.

## `sources/bpf-next/drivers/scsi/qedf/qedf_io.c`
Implements the main I/O engine: command pool allocation, SG mapping, task initialization, queuecommand path, normal SCSI completion, error/warning CQE handling, ABTS/cleanup/TMF flows, unsolicited frame delivery, and middle-path buffer management.

- Important symbols: allocation/lifetime core `qedf_cmd_mgr_alloc/free`, `qedf_alloc_cmd`, `qedf_release_cmd`; submission path `qedf_post_io_req`, `qedf_queuecommand`; completion/error path `qedf_scsi_completion`, `qedf_scsi_done`, `qedf_process_warning_compl`, `qedf_process_error_detect`, `qedf_process_abts_compl`, `qedf_process_cleanup_compl`, `qedf_process_tmf_compl`, `qedf_process_unsol_compl`; recovery helpers `qedf_initiate_abts`, `qedf_initiate_cleanup`, `qedf_flush_active_ios`, `qedf_execute_tmf`; middle-path helpers `qedf_init_mp_req`, `qedf_init_mp_task`; task builders `qedf_init_task`, `qedf_build_fcp_cmnd`.
- Dependencies: SCSI DMA mapping/unmapping, libfc host/rport types, QED firmware task init helpers (`init_initiator_*_fcoe_task`), workqueues/completions, and HSI types from `qedf_hsi.h`.
- Integration role: this is the operational center of the driver. It converts SCSI commands into firmware SQEs, tracks task IDs and resources, decodes CQEs back into SCSI/libfc events, and coordinates all abort/cleanup/reset escalation.
- Risks: concurrency/lifetime complexity is very high. The same `qedf_ioreq` object transitions through normal I/O, ABTS, cleanup, RRQ, and timeout work; correctness depends on matching `kref_get/put`, flag tests, and work cancellation. `qedf_release_cmd()` decrements `fcport->num_active_ios` and clears ownership late, so stale pointers during racing completions are a concern. Flush paths iterate the full task array while mixing command-manager lock, rport lock, and async work cancellation.
- Study notes: read in this order: `qedf_alloc_cmd()` -> `qedf_post_io_req()` -> `qedf_scsi_completion()` -> `qedf_release_cmd()`. Then study exceptional flows: warning/error CQE -> ABTS -> RRQ or cleanup -> flush/TMF. The comments with IDs `001`-`004` mark important refcount transitions.
