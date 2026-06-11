## `sources/bpf-next/drivers/scsi/qedf/qedf_main.c`
Purpose: main FCoE offload driver implementation for QLogic/Marvell FastLinQ adapters. It owns PCI probe/remove, libfc/libfcoe/scsi host integration, LL2 frame transport, connection offload/upload, interrupt/completion handling, NPIV vport lifecycle, error recovery, and firmware/driver telemetry callbacks.

Important symbols/configuration:
- Module params shape runtime behavior: `dev_loss_tmo`, `fipvlan_retries`, `fallback_vlan`, `default_prio`, `queue_depth`, `max_lun`, `link_down_tmo`, `retry_delay`, `dcbx_no_wait`, `enable_recovery`, debug/dump toggles.
- Core callbacks/templates: `qedf_cb_ops`, `qedf_host_template`, `qedf_lport_template`, `qedf_fc_transport_fn`, `qedf_fc_vport_transport_fn`, `qedf_pci_driver`.
- Major state machines: link/DCBX/FIP VLAN handling (`qedf_link_update`, `qedf_handle_link_update`, `qedf_link_recovery`), rport offload lifecycle (`qedf_rport_event_handler`), recovery (`qedf_recovery_handler`), CQE processing (`qedf_process_cqe`), LL2 send/receive (`qedf_xmit`, `qedf_ll2_rx`, `qedf_recv_frame`).
- Firmware resource setup: status blocks, global queues, BDQ/PBLs, per-rport SQs, PF params via `qed_ops`.

Dependencies:
- Tight coupling to kernel SCSI/libfc/libfcoe/FC transport and to `qed` firmware ops (`qed_fcoe_ops`, LL2/common callbacks).
- Uses PCI, DMA-coherent memory, MSI-X, phylink capability bitmaps, workqueues, completions, RCU, krefs, mempools.

Integration role:
- Bridges Linux FC stack traffic to hardware offload sessions. Control-plane frames may go through LL2/FIP, while established sessions are offloaded to firmware queues. Probe wires the adapter into both PCI and FC/SCSI subsystems; remove/recovery unwinds that stack carefully.

Risks:
- Cleanup/error paths are dense and multi-stage; `qedf_prepare_sb()` always returns `0` even on allocation failure after `goto err`, which looks like a latent bug in probe error handling.
- Many races are managed by flags/atomics/workqueues; link/recovery/unload overlap is a major correctness hotspot.
- Some waits are fixed-time polling (`msleep` loops for FCF selection, uploads, STAG), so recovery latency and timeout sensitivity matter.
- Frame filtering and offload session lookup depend on correct FC/MAC/VLAN state; mismatches silently drop traffic.

Study notes:
- Read this as four subsystems: probe/resource setup, link/FIP discovery, rport/session offload, and IRQ/CQE fastpath.
- `qedf_xmit` and `qedf_recv_frame` are the clearest data-path entry points.
- Recovery mode intentionally preserves some OS objects while reinitializing hardware-facing state; compare `__qedf_probe(...RECOVERY)` vs normal probe/remove paths.

## `sources/bpf-next/drivers/scsi/qedf/qedf_version.h`
Purpose: version manifest for the FCoE driver.

Important symbols/configuration:
- `QEDF_VERSION "8.42.3.0"`
- Split numeric components: `QEDF_DRIVER_MAJOR_VER`, `...MINOR_VER`, `...REV_VER`, `...ENG_VER`.

Dependencies:
- Consumed by probe banner logging, FDMI/host attribute strings, slowpath driver version fields, module metadata.

Integration role:
- Keeps human-readable and structured version values aligned for firmware registration and transport-visible strings.

Risks:
- Manual duplication between string and numeric fields can drift.

Study notes:
- Small file, but version constants flow into both user-visible reporting and firmware handshake metadata.

## `sources/bpf-next/drivers/scsi/qedi/Kconfig`
Purpose: kernel build configuration entry for the QEDI iSCSI initiator offload driver.

Important symbols/configuration:
- `config QEDI` is `tristate`.
- Hard deps: `PCI && SCSI && UIO`, plus `QED`.
- Selected helpers/features: `SCSI_ISCSI_ATTRS`, `QED_LL2`, `QED_OOO`, `QED_ISCSI`, `ISCSI_BOOT_SYSFS`.

Dependencies:
- Requires the QED core and UIO support, implying both kernel-space offload and user-visible control/memory mapping pieces.

Integration role:
- Enables the full `qedi` module build and ensures prerequisite QED/iSCSI support is pulled in.

Risks:
- UIO dependency is mandatory, so platforms disabling UIO cannot build this driver even if core iSCSI offload is desired.

Study notes:
- `select QED_LL2` is important: much of the visible code assumes LL2 is available for control/receive paths.

## `sources/bpf-next/drivers/scsi/qedi/Makefile`
Purpose: object composition for the QEDI module.

Important symbols/configuration:
- Main aggregate object: `qedi.o`.
- Always-built objects: `qedi_main.o qedi_iscsi.o qedi_fw.o qedi_sysfs.o qedi_dbg.o qedi_fw_api.o`.
- Conditional debugfs support: `qedi_debugfs.o` under `CONFIG_DEBUG_FS`.

Dependencies:
- Mirrors the code split between core lifecycle, iSCSI transport, firmware formatting, sysfs, and debug support.

Integration role:
- Shows `qedi_fw.c` and `qedi_fw_api.c` are separate: one handles live request/completion logic, the other builds firmware task contexts/WQEs.

Risks:
- None in logic, but debugfs code is compiled out entirely without `CONFIG_DEBUG_FS`, affecting recovery/debug behavior visibility.

Study notes:
- Useful roadmap for navigating the driver by responsibility.

## `sources/bpf-next/drivers/scsi/qedi/qedi.h`
Purpose: primary shared header for the iSCSI offload driver, defining driver-wide constants, core structs, queue formats, tracing records, and adapter context.

Important symbols/configuration:
- Mode constants: `QEDI_MODE_NORMAL/RECOVERY/SHUTDOWN`.
- Scale limits: `QEDI_MAX_ISCSI_TASK`, `QEDI_MAX_ISCSI_CONNS_PER_HBA`, `MAX_OUTSTANDING_TASKS_PER_CON`, `QEDI_BDQ_NUM`, `QEDI_BDQ_BUF_SIZE`.
- Queue/resource structs: `qedi_glbl_q_params`, `global_queue`, `qedi_fastpath`, `iscsi_cid_queue`, `qedi_bdq_buf`.
- Main adapter state: `struct qedi_ctx`, containing QED device handles, queues, LL2/UIO state, task maps, workqueues, tracing buffers, offload counts, stats lock.
- Tracing/logging structure: `qedi_io_log`.
- Inline helper: `qedi_get_task_mem()`.

Dependencies:
- Pulls in SCSI transport, libiscsi, UIO, QED iSCSI/LL2 interfaces, driver debug/version/NVM headers.

Integration role:
- Central ABI between source files. The fields in `qedi_ctx` explain how other compilation units share ownership of connections, queues, interrupts, and recovery state.

Risks:
- `qedi_ctx` is large and highly mutable; many flags/locks imply concurrency complexity.
- Some numeric limits are firmware-facing and correctness-critical; changing them without matching HSI/firmware expectations would be dangerous.

Study notes:
- Treat `qedi_ctx` as the top-level mental model.
- `task_idx_map`, `itt_map`, `cid_que`, and `global_queues` are key to understanding request/completion correlation.

## `sources/bpf-next/drivers/scsi/qedi/qedi_dbg.c`
Purpose: logging backend for QEDI debug macros.

Important symbols/configuration:
- Exported log functions: `qedi_dbg_err`, `qedi_dbg_warn`, `qedi_dbg_notice`, `qedi_dbg_info`.
- Uses global mask `qedi_dbg_log` to gate all but error logs.
- Log format includes PCI device name, function, line, and host number when context exists.

Dependencies:
- Depends on `qedi_dbg_ctx` from `qedi_dbg.h` and kernel `pr_*` logging.

Integration role:
- Provides uniform low-overhead debug output across the driver; most call sites use macros from `qedi_dbg.h`.

Risks:
- Warn/notice/info logging is mask-controlled, so missing mask configuration can hide important diagnostics.
- No rate limiting here; callers must avoid hot-path spam.

Study notes:
- Error logs always print; the rest are selectively enabled by category bitmask.

## `sources/bpf-next/drivers/scsi/qedi/qedi_dbg.h`
Purpose: debug/logging API and debugfs support declarations.

Important symbols/configuration:
- Bitmask categories like `QEDI_LOG_INFO`, `QEDI_LOG_CONN`, `QEDI_LOG_SCSI_TM`, `QEDI_LOG_UIO`, `QEDI_TRACK_TID`, `QEDI_LOG_WARN`.
- `struct qedi_dbg_ctx` stores `host_no`, `pdev`, and debugfs dentries.
- Logging macros: `QEDI_ERR`, `QEDI_WARN`, `QEDI_NOTICE`, `QEDI_INFO`.
- Debugfs abstractions: `qedi_list_of_funcs`, `qedi_debugfs_ops`, `qedi_dbg_fileops*`.

Dependencies:
- Includes QED HSI/common headers to support broader driver debugging context.

Integration role:
- Shared contract for all driver logging and per-host debugfs registration.

Risks:
- Very broad bitmask namespace; some bits (`TRACK_*`) imply special runtime assumptions noted in comments.
- Macro-based logging hides format costs unless guarded by mask in callee.

Study notes:
- The category layout is a good map of driver concerns: LL2, connection, TMF, NPIV-style session management, UIO, TID tracking.

## `sources/bpf-next/drivers/scsi/qedi/qedi_debugfs.c`
Purpose: debugfs implementation for per-host inspection and a recovery-control toggle.

Important symbols/configuration:
- Global `qedi_do_not_recover` kill switch.
- Tree lifecycle: `qedi_dbg_init`, `qedi_dbg_exit`, `qedi_dbg_host_init`, `qedi_dbg_host_exit`.
- Exposed files: `gbl_ctx`, `do_not_recover`, `io_trace`.
- Seqfile handlers dump CQ/status block state and the rolling I/O trace buffer.

Dependencies:
- Built only under `CONFIG_DEBUG_FS`.
- Consumes `qedi_ctx`, fastpath/queue state, and log buffer from core driver state.

Integration role:
- Operational introspection layer. `do_not_recover` is consulted by TMF abort logic in `qedi_fw.c`, so this file is not purely observational.

Risks:
- `qedi_dbg_do_not_recover_cmd_write()` uses `strncmp` directly against a `__user` buffer without copying it into kernel memory first; that is a notable correctness/safety smell in visible code.
- Debugfs toggles can materially alter recovery behavior.

Study notes:
- `gbl_ctx` is useful for understanding queue producer/consumer divergence during completion debugging.
- `io_trace` mirrors fields from `struct qedi_io_log` in circular order starting at `io_trace_idx`.

## `sources/bpf-next/drivers/scsi/qedi/qedi_fw.c`
Purpose: firmware-facing request/completion engine for iSCSI. It formats control/data tasks, processes solicited/unsolicited CQEs, manages cleanup/TMF flows, and maps SCSI scatter-gather buffers into firmware SGEs.

Important symbols/configuration:
- Completion handlers: `qedi_process_login_resp`, `qedi_process_text_resp`, `qedi_process_logout_resp`, `qedi_process_tmf_resp`, `qedi_scsi_completion`, `qedi_process_async_mesg`, `qedi_process_reject_mesg`, `qedi_process_nopin_mesg`.
- Fastpath dispatcher: `qedi_fp_process_cqes`.
- Send paths: `qedi_send_iscsi_login/logout/tmf/text/nopout`, `qedi_iscsi_send_ioreq`, `qedi_iscsi_cleanup_task`.
- Cleanup/recovery helpers: `qedi_cleanup_all_io`, `qedi_clearsq`, `qedi_abort_work`, `qedi_wait_for_cleanup_request`.
- SG/DMA helpers: `qedi_map_scsi_sg`, `qedi_split_bd`, `qedi_iscsi_map_sg_list`, `qedi_iscsi_unmap_sg_list`, `qedi_trace_io`.

Dependencies:
- Deeply tied to libiscsi task/session/connection objects, QED endpoint doorbells/WQEs, and HSI builders from `qedi_fw_api.c`.
- Uses adapter-global mappings like `cid_que.conn_cid_tbl`, task ID allocators, and BDQ buffers.

Integration role:
- This is the live protocol/data path between libiscsi SCSI tasks and firmware queues. `qedi_main`-style infrastructure is absent here; instead this file assumes the adapter, endpoints, and task contexts already exist and focuses on per-PDU/per-I/O operations.

Risks:
- Many list deletions are conditional because tasks may complete in competing contexts; list-state bugs are a major concern.
- Cleanup/TMF code mixes wait queues, workqueues, task states, and session locks; abort races are a prime study area.
- SG mapping has special cases for cached/slow SGLs and page-boundary splits; correctness depends on firmware expectations and buffer alignment.
- Unsolicited BDQ buffer recycling is manual and doorbell-driven.

Study notes:
- Read in this order: CQE dispatcher, control-PDU completions, SCSI completion, TMF/cleanup, then send-side formatting.
- `qedi_cleanup_all_io()` explains how the driver escalates from per-command cleanup to wider recovery.
- `qedi_trace_io()` shows what observability the driver retains for request/response CPU locality.

## `sources/bpf-next/drivers/scsi/qedi/qedi_fw_api.c`
Purpose: low-level firmware task-context/WQE construction library. It converts host-side task parameters into on-device task contexts and SQEs for reads/writes, midpath control PDUs, DIF, and cleanup.

Important symbols/configuration:
- Core helpers: `init_scsi_sgl_context`, `calc_rw_task_size`, `init_dif_context_flags`, `init_sqe`, `init_default_iscsi_task`, `init_ustorm_task_contexts`, `init_rtdif_task_context`, `set_local_completion_context`.
- Public builders: `init_initiator_rw_iscsi_task`, `init_initiator_login_request_task`, `init_initiator_nop_out_task`, `init_initiator_logout_request_task`, `init_initiator_tmf_request_task`, `init_initiator_text_request_task`, `init_cleanup_task`.
- Slow-SGL heuristic: `scsi_is_slow_sgl()` using `SCSI_NUM_SGES_SLOW_SGL_THR` and `small_mid_sge`.

Dependencies:
- Depends on QED/QEDI hardware interface structs in `qedi_hsi.h`, `qedi_fw_iscsi.h`, `qedi_fw_scsi.h`, and endianness macros/bitfield helpers from QED headers.

Integration role:
- Pure formatter layer beneath `qedi_fw.c`: callers populate abstract task parameters, then these routines stamp firmware-consumable contexts and WQEs.

Risks:
- This code is ABI-sensitive: field packing, endian conversion, and flag bits must exactly match firmware expectations.
- Bugs here would be silent and systemic because every task type funnels through these builders.

Study notes:
- `init_default_iscsi_task()` seeds common context fields; task-type-specific builders then overlay transport, SGL, and DIF details.
- Distinguish context consumers: ystorm/mstorm/ustorm/rdif/tdif are different firmware engines/contexts, so field placement matters.

## `sources/bpf-next/drivers/scsi/qedi/qedi_fw_iscsi.h`
Purpose: public interface for iSCSI firmware task builders.

Important symbols/configuration:
- `struct iscsi_task_params`: common per-task inputs including context pointer, SQE pointer, IO sizes, connection ID, task ID, and CQ RSS number.
- `struct iscsi_conn_params`: session/connection limits used for RW task setup (`first_burst_length`, `max_send_pdu_length`, `max_burst_length`, `initial_r2t`, `immediate_data`).
- Declares all `init_initiator_*` and `init_cleanup_task()` entry points.

Dependencies:
- Includes `qedi_fw_scsi.h`; callers must already have QEDI/QED HSI types in scope.

Integration role:
- Clean boundary between protocol logic (`qedi_fw.c`) and HSI context formatting (`qedi_fw_api.c`).

Risks:
- Interface is small but heavily relied upon; incorrect field initialization by callers would propagate straight into firmware state.

Study notes:
- This header is the best quick inventory of supported task types.

## `sources/bpf-next/drivers/scsi/qedi/qedi_fw_scsi.h`
Purpose: shared parameter types for SGL and DIF metadata passed into firmware task builders.

Important symbols/configuration:
- `struct scsi_sgl_task_params`: SGL pointer, DMA address, total size, SGE count, `small_mid_sge` hint.
- `struct scsi_dif_task_params`: extensive DIF/T10 PI configuration, including tags, masks, guard/protection types, host/network placement, validation/forwarding knobs.
- `struct scsi_initiator_cmd_params`: extended CDB SGE and sense buffer DMA address.

Dependencies:
- Uses HSI types like `struct scsi_sge` and `struct regpair`.

Integration role:
- Encapsulates the firmware-facing metadata that `qedi_fw_api.c` needs without exposing higher-level libiscsi or SCSI objects.

Risks:
- DIF parameter combinations are subtle; callers must set mutually coherent flags.

Study notes:
- Most normal I/O likely uses only `scsi_sgl_task_params`; DIF fields matter for integrity-enabled paths.

## `sources/bpf-next/drivers/scsi/qedi/qedi_gbl.h`
Purpose: cross-file global declarations for the QEDI driver.

Important symbols/configuration:
- Externs for debug controls (`qedi_do_not_recover`, `qedi_io_tracing`), transport templates, QED ops, debugfs ops, sysfs groups.
- Declares major helper APIs for SQ allocation, task send/cleanup, ITT/TID mapping, error/recovery, CQE processing, ID allocation, and queue clearing.

Dependencies:
- Includes `qedi_iscsi.h`, so it sits above lower-level firmware headers and below full driver implementation.

Integration role:
- Glue header joining `qedi_main`, `qedi_iscsi`, `qedi_fw`, sysfs, and debug modules.

Risks:
- Broad global surface makes module boundaries loose; many routines can mutate shared state.

Study notes:
- Good “index” header for locating implementation files by function family.

## `sources/bpf-next/drivers/scsi/qedi/qedi_hsi.h`
Purpose: minimal driver-local wrapper around QED hardware/software interface headers, plus a local iSCSI command queue element definition.

Important symbols/configuration:
- Includes `common_hsi.h`, `storage_common.h`, `tcp_common.h`, `iscsi_common.h`.
- Defines `struct iscsi_cmdqe`.
- Defines `enum iscsi_cmd_hdr_type` for BHS/AHS layout classification.

Dependencies:
- Entirely HSI-oriented; bridges generic QED protocol headers into QEDI-specific firmware formatting code.

Integration role:
- Common type foundation used by the firmware API layer and any code that needs exact command queue layout.

Risks:
- HSI headers are ABI-critical; mismatches with firmware would break protocol offload.
- This file is intentionally thin, so version skew would be hard to detect here alone.

Study notes:
- Use this as the entry point for understanding the raw firmware-visible structures before reading `qedi_fw_api.c`.
