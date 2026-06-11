# Research: sources/bpf-next/drivers/scsi/scsi_error.c

Source group: `group-003273-1344a58edbe2`
Grouped report: `Docs/researches/groups/group-003273-1344a58edbe2_research.md`

## `sources/bpf-next/drivers/scsi/scsi_error.c`
- Purpose: the SCSI mid-layer error-handling engine: timeout handling, abort scheduling, sense interpretation, retry policy, reset escalation, EH-thread orchestration, and reset ioctl support.
- Important symbols: entry points `scsi_schedule_eh()`, `scsi_timeout()`, `scsi_eh_scmd_add()`, `scsi_check_sense()`, `scsi_decide_disposition()`, `scsi_error_handler()`, `scsi_ioctl_reset()`, plus EH-command helpers `scsi_eh_prep_cmnd()`, `scsi_eh_restore_cmnd()`, and `scsi_send_eh_cmnd()`.
- Dependencies: LLDD error callbacks in `hostt` (`eh_abort_handler`, `eh_*_reset_handler`, `eh_timed_out`, `eh_should_retry_cmd`), device handlers via `sdev->handler->check_sense`, transport EH override via `transportt->eh_strategy_handler`, and work/completion primitives.
- Integration role: sits between normal completion in `scsi_lib.c` and device/host recovery. `scsi_timeout()` either schedules an abort work item or moves commands into `eh_cmd_q`; the per-host `scsi_error_handler()` thread drains that queue and escalates through STU, BDR, target reset, bus reset, and host reset.
- Risks: concurrency is subtle around `host_failed`, `scsi_host_busy()`, `SCMD_STATE_COMPLETE`, `eh_abort_list`, and RCU-based wakeup ordering; retry policy is distributed across sense analysis, host bytes, request failfast flags, and runtime deadlines; EH command submission temporarily rewrites the live `scsi_cmnd`, including encryption context when `CONFIG_BLK_INLINE_ENCRYPTION` is enabled.
- Study notes: good flow to trace is `scsi_timeout()` -> `scsi_abort_command()` / `scsi_eh_scmd_add()` -> `scsi_error_handler()` -> `scsi_unjam_host()` -> `scsi_eh_get_sense()` / `scsi_eh_ready_devs()` -> `scsi_eh_flush_done_q()`. Also note the sense-to-ML-status mapping (`SCSIML_STAT_*`) that later affects block-layer error reporting.
