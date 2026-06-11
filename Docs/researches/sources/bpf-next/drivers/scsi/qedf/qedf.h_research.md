# Research: sources/bpf-next/drivers/scsi/qedf/qedf.h

Source group: `group-003254-e99a7d51699b`
Grouped report: `Docs/researches/groups/group-003254-e99a7d51699b_research.md`

## `sources/bpf-next/drivers/scsi/qedf/qedf.h`
Defines the driver’s core ABI-facing types, limits, state flags, and cross-file entry points for the QLogic FCoE offload path. It is the central contract between queueing, ELS/TMF handling, LL2/FIP plumbing, debug surfaces, and firmware task setup.

- Important symbols: `struct qedf_ctx` is the adapter-global state; `struct qedf_rport` is the offloaded remote port/session; `struct qedf_ioreq` is the per-exchange/task object with refcount, timers, callback slots, task context pointers, and recovery flags; `struct qedf_cmd_mgr` owns the 2048-entry task pool (`FCOE_PARAMS_NUM_TASKS`).
- Configuration/limits: queue/task sizing is hard-coded via `NUM_TASKS_PER_CONNECTION`, `NUM_RW_TASKS_PER_CONNECTION`, `GBL_RSVD_TASKS`, `QEDF_MAX_BDS_PER_CMD`, `QEDF_PAGE_SIZE`, `QEDF_ABORT_TIMEOUT`, `QEDF_TM_TIMEOUT`, and `QEDF_CLEANUP_TIMEOUT`. Debug defaults come from `QEDF_DEFAULT_LOG_MASK`.
- Dependencies: tightly coupled to libfc/libfcoe (`fc_lport`, `fc_rport`, `fc_frame`, FIP/FC headers), SCSI midlayer (`scsi_cmnd`, TCQ), and QED firmware/LL2 interfaces (`qed_if.h`, `qed_fcoe_if.h`, `qed_ll2_if.h`, `drv_fcoe_fw_funcs.h`, `qedf_hsi.h`).
- Integration role: all implementation files consume these structs/flags/macros; the external prototypes show the major driver subsystems: queuecommand, ABTS/cleanup/TMF, ELS/REC/SRR/RRQ, FIP LL2 I/O, CQE dispatch, sysfs, and debug hooks.
- Risks: many state flags are numeric `#define`s rather than enums; there is a dense mix of atomic state, bit flags, completions, and delayed work across shared objects, so lifetime mistakes are a primary hazard. `struct qedf_ioreq` is reused heavily and depends on consistent flag/reset discipline.
- Study notes: trace `qedf_ioreq` lifecycle first, then `qedf_rport` queue fields (`free_sqes`, SQ indices, flags), then `qedf_ctx` workqueues/timers/BDQ/debug members.
