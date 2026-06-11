## `sources/bpf-next/drivers/scsi/qla2xxx/qla_init.c`

Partial chunk covering FCP priority handling, multi-queue qpair lifecycle, vendor statistics, and port isolation control for the QLogic `qla2xxx` Fibre Channel SCSI driver.

**Purpose**
This section manages per-target FCP command priority, creates/deletes request/response queue pairs for multi-queue operation, exposes/reset driver statistics, and implements host port disable/enable paths.

**Important symbols and behavior**
- `qla24xx_get_fcp_prio()` scans `ha->fcp_prio_cfg->entry[]` for valid priority rules matching source/destination PID or WWPN. Wildcards are represented by `INVALID_PORT_ID` for PIDs and `(uint64_t)-1` for WWNs.
- `qla24xx_update_fcport_fcp_prio()` applies a priority to a target `fc_port_t`; P3P hardware stores the masked value locally, while other hardware calls `qla24xx_set_fcp_prio()`.
- `qla24xx_update_all_fcp_prio()` iterates `vha->vp_fcports` and applies priority updates to logged-in ports.
- `qla2xxx_create_qpair()` allocates and initializes a `struct qla_qpair`, assigns a qpair ID, reserves an MSI-X vector, creates response then request queues, sets CPU affinity, DIF/DIX support, SRB mempool, and buffer pool.
- `qla2xxx_delete_qpair()` tears down buffer pools, firmware queues, DSD DMA allocations, qpair maps, list membership, and mempool storage.
- `qla2x00_count_set_bits()` uses Brian Kernighan’s bit-counting algorithm for `u32` stat flags.
- `qla2x00_get_num_tgts()` counts `FCT_TARGET` ports on `vha->vp_fcports`.
- `qla2xxx_reset_stats()`, `qla2xxx_start_stats()`, and `qla2xxx_stop_stats()` clear host/target counters based on `QLA2XX_*` flags.
- `qla2xxx_get_ini_stats()` fills `ql_vnd_host_stats_resp` entries for requested initiator stats plus optional per-target short-link-down stats.
- `qla2xxx_get_tgt_stats()` fills a single target stat entry using `rport->dd_data`.
- `qla2xxx_disable_port()` marks the port isolated and performs abort/session cleanup if online.
- `qla2xxx_enable_port()` clears isolation, marks the VHA online, sets `ISP_ABORT_NEEDED`, and wakes DPC recovery.

**Dependencies and integration**
This code is tightly integrated with kernel SCSI/FC structures (`Scsi_Host`, `fc_rport`, `fc_port_t`), qla2xxx hardware state (`qla_hw_data`, `scsi_qla_host_t`), firmware mailbox/queue routines, MSI-X state, DMA pools, Linux lists, spinlocks, mutexes, mempools, and driver logging/debug macros. Queue lifecycle depends on `qla25xx_create_rsp_que()`, `qla25xx_create_req_que()`, and matching delete calls. Port enable/disable integrates with ISP abort/DPC recovery machinery.

**Risks and edge cases**
- `qla24xx_update_all_fcp_prio()` overwrites `ret` for each port, so the return value reflects only the last attempted port, not aggregate success/failure.
- `qla2xxx_create_qpair()` reserves qpair IDs and MSI-X vectors before firmware queue creation; failure labels carefully unwind, but correctness depends on non-null `qpair->req`/`rsp` assumptions in delete helpers.
- `qla2xxx_delete_qpair()` sets `delete_in_progress` before operations but does not show synchronization with users of the qpair in this chunk.
- Stats writers do not check `size` against the number of response entries written; buffer sizing must be guaranteed by callers.
- `qla2xxx_get_tgt_stats()` assumes `rport->dd_data` contains a valid `fc_port_t *`.
- FCP priority matching requires both source and destination PID matches, or both source and destination WWN matches; mixed PID/WWN partial matches do not qualify.

**Study notes**
The qpair creation path is a useful model of kernel driver resource acquisition ordering: allocate object, reserve IDs under `mq_lock`, bind MSI-X, create firmware queues, allocate software pools, then mark online. The failure labels are ordered to undo only resources acquired so far. For statistics, note the flag-driven ABI shape: response entries are emitted in fixed initiator-stat order, with target entries appended afterward when `QLA2XX_TGT_SHT_LNK_DOWN`/`BIT_17` is requested.
