# Research: sources/bpf-next/drivers/scsi/mpi3mr/mpi3mr_os.c

Source group: `group-003238-feeaa90d73e2`
Grouped report: `Docs/researches/groups/group-003238-feeaa90d73e2_research.md`

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi3mr_os.c`

Purpose: main Linux OS/SCSI/PCI integration layer for the Broadcom `mpi3mr` MPI3 storage controller driver. It wires controller discovery, SCSI host registration, request submission/completion, firmware event handling, task management, error recovery, suspend/resume, and PCI error handling into kernel subsystems.

Important symbols/configuration:
- Global/module state: `mrioc_list`, `mrioc_ida`, `event_counter`, `warn_non_secure_ctlr`.
- Module params shape runtime behavior: `prot_mask`, `prot_guard_mask`, `logging_level`, `max_sgl_entries`.
- Core request path: `mpi3mr_qcmd()`, `mpi3mr_host_tag_for_scmd()`, `mpi3mr_prepare_sg_scmd()`, `mpi3mr_build_sg_scmd()`, `mpi3mr_setup_eedp()`, `mpi3mr_process_op_reply_desc()`.
- Firmware event pipeline splits top-half vs worker bottom-half: `mpi3mr_os_handle_events()`, `mpi3mr_fwevt_add_to_list()`, `mpi3mr_fwevt_worker()`, `mpi3mr_fwevt_bh()`.
- Device model maintenance centers on `mpi3mr_tgt_dev` list helpers and `mpi3mr_update_tgtdev()`, `mpi3mr_refresh_tgtdevs()`, `mpi3mr_report_tgtdev_to_host()`, `mpi3mr_remove_tgtdev_from_host()`.
- Error handling/task management: `mpi3mr_issue_tm()`, `mpi3mr_eh_abort()`, `mpi3mr_eh_dev_reset()`, `mpi3mr_eh_target_reset()`, `mpi3mr_eh_host_reset()`, plus device-removal handshake helpers `mpi3mr_dev_rmhs_*`.
- PCI/driver lifecycle: `mpi3mr_probe()`, `mpi3mr_remove()`, `mpi3mr_shutdown()`, `mpi3mr_suspend()`, `mpi3mr_resume()`, PCI AER callbacks, `mpi3mr_init()/mpi3mr_exit()`.
- Host template `mpi3mr_driver_template` is the kernel-facing contract for queueing, scan, reset, device/target allocation, polling, limits, and sysfs groups.

Dependencies and interfaces:
- Heavy coupling to Linux SCSI midlayer, blk-mq, workqueues, PCI core, power management, SAS transport, DMA mapping, kref/IDA/list/spinlock primitives.
- Relies on many controller-specific helpers/macros/types from `mpi3mr.h` and sibling implementation units: admin/op request posting, reset handling, transport, trigger/log save, SAS expander/port management, resource allocation, watchdogs.
- Data-path ABI is MPI3 firmware request/reply structures such as `mpi3_scsi_io_request`, `mpi3_scsi_io_reply`, task management requests, event notifications, and device/enclosure pages.

Integration role:
- Acts as the bridge between kernel block/SCSI requests and MPI3 firmware messages.
- Maintains mirrored controller topology in software (`tgtdev`, enclosure, SAS expander/port lists) and exposes/hides devices to the SCSI core as firmware events arrive.
- Converts firmware completion/event semantics into Linux-visible outcomes: `scmd->result`, sense data, queue depth changes, request blocking/unblocking, scan lifecycle, and sysfs-visible event counters.

Risks and tricky areas:
- Concurrency is dense: multiple lists/bitmaps protected by different spinlocks, plus workqueue reference counting via `kref`; mistakes here would leak events or race device removal.
- `mpi3mr_process_op_reply_desc()` has complex completion/status mapping and throttle accounting; wrong ordering could double-unmap DMA, lose sense data, or mis-handle in-flight throttling state.
- Device removal handshake uses delayed command queues and retry logic; interactions with reset/unrecoverable states are subtle.
- Event processing intentionally avoids deadlock in `mpi3mr_cleanup_fwevt_list()` when reset originates from current work item; that control flow is fragile.
- Queue-depth/throttling logic mutates target state from both I/O completion and event contexts.
- Some paths intentionally complete commands locally (`UNMAP` checks, shutdown filtering, removed-device TUR handling), so behavior depends on controller/device type and PCI revision.
- Probe rejects “non secure” controllers based on PCI DSN capability parsing; failure semantics are unusual (`return 1` for invalid/tampered controller).

Study notes:
- Read this file in four passes: lifecycle/probe-remove, event path, I/O path, then error recovery/task management.
- Track three core private structs while studying: `mpi3mr_ioc`, `mpi3mr_tgt_dev`, and per-command `scmd_priv`; most behavior is state transitions on these objects.
- The top-half/bottom-half split matters: top-half blocks/unblocks I/O or starts handshakes immediately, bottom-half performs slower topology/device exposure work.
- The driver supports SAS/SATA, PCIe/NVMe, and virtual disks with different hide/expose and timeout logic; `mpi3mr_update_tgtdev()` is the key type-dispatch point.
- For binary/ABI relevance, focus on how CDBs, SGLs, EEDP metadata, host tags, and reply descriptors are encoded/decoded.
