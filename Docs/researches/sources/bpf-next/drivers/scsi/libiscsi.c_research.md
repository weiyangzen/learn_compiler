# Research: sources/bpf-next/drivers/scsi/libiscsi.c

Source group: `group-003218-c25f33eab426`
Grouped report: `Docs/researches/groups/group-003218-c25f33eab426_research.md`

## `sources/bpf-next/drivers/scsi/libiscsi.c`
- Purpose: core iSCSI session/connection/task library for SCSI transports. It owns task allocation, PDU preparation/completion, CmdSN/StatSN tracking, queueing, host/session/connection lifecycle, timeout handling, and SCSI error recovery/TMF flows.
- Important symbols:
  - Debug knobs: `debug_libiscsi_conn`, `debug_libiscsi_session`, `debug_libiscsi_eh`, plus `ISCSI_DBG_*` trace/print macros.
  - TX/RX scheduling: `iscsi_conn_queue_xmit()`, `iscsi_conn_queue_recv()`, `iscsi_data_xmit()`, `iscsi_xmitworker()`.
  - PDU building: `iscsi_prep_scsi_cmd_pdu()`, `iscsi_prep_data_out_pdu()`, `iscsi_prep_ecdb_ahs()`, `iscsi_prep_mgmt_task()`.
  - Task lifetime: `iscsi_alloc_task()`, `iscsi_free_task()`, `iscsi_get_task()`, `iscsi_put_task()`, `iscsi_complete_task()`.
  - RX dispatch: `__iscsi_complete_pdu()` routes login/text/logout/nop/tmf/SCSI responses and updates session sequencing.
  - EH/TMF: `iscsi_eh_cmd_timed_out()`, `iscsi_eh_abort()`, `iscsi_eh_device_reset()`, `iscsi_eh_session_reset()`, `iscsi_eh_recover_target()`.
  - Resource/setup: `iscsi_pool_init/free()`, `iscsi_host_alloc/add/remove/free()`, `iscsi_session_setup/free/teardown()`, `iscsi_conn_setup/start/stop/bind/unbind/teardown()`.
- Dependencies/integration:
  - Relies heavily on SCSI midlayer (`scsi_done`, `Scsi_Host`, `scsi_cmnd`, EH return codes) and iSCSI transport callbacks in `session->tt` such as `alloc_pdu`, `init_task`, `cleanup_task`, `xmit_task`, `parse_pdu_itt`, `check_protection`.
  - Exports many GPL symbols consumed by software/offload transports such as `libiscsi_tcp`.
  - Uses per-session `frwd_lock` and `back_lock`, workqueues from `struct iscsi_host`, timers, kfifo task pools, and sysfs parameter plumbing.
- Risks:
  - Concurrency is intricate: task refs, dual locks, workqueue paths, timer callbacks, and lock dropping/reacquiring around RX/TMF paths make lifetime bugs possible.
  - Several paths assume invariants with `BUG_ON`/`WARN_ON`; bad transport implementations or corrupted peer input can escalate sharply.
  - `iscsi_set_param()` uses `sscanf()` without strong validation/range checks for many numeric fields.
  - Session age and ITT encoding must stay consistent across transport implementations or completions will misroute.
- Study notes:
  - Read this as the control-plane/state-machine layer; transport-specific data movement is delegated out.
  - The queue split is meaningful: `mgmtqueue`, `requeue`, `cmdqueue`, plus `conn->task` retry staging.
  - `queued_cmdsn`, `cmdsn`, `exp_cmdsn`, `max_cmdsn` are central to admission control and recovery behavior.
  - TMF restrictions intentionally gate new command/data traffic during abort/reset handling.
