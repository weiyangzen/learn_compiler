# Research: sources/bpf-next/drivers/scsi/libsas/sas_scsi_host.c

Source group: `group-003219-f24d7c81355f`
Grouped report: `Docs/researches/groups/group-003219-f24d7c81355f_research.md`

## `sources/bpf-next/drivers/scsi/libsas/sas_scsi_host.c`
Purpose: SCSI host glue for libsas: queueing commands, translating task completion status, running error handling, issuing internal aborts/TMFs, and binding SAS devices to SCSI targets/devices.

Important symbols/configuration:
- Command execution:
  - `sas_create_task()`: builds SSP `sas_task` from `scsi_cmnd`, sets LUN, scatterlist, data direction, and completion callback.
  - `sas_queuecommand()`: fast-path dispatch; SATA commands go through libata `ata_sas_queuecmd()`, SAS commands through LLDD `lldd_execute_task()`.
  - `sas_end_task()` / `sas_scsi_task_done()`: translate `task_status_struct` into `scsi_cmnd->result`, copy sense, set residuals, free task, and invoke `scsi_done()`.
- EH plumbing:
  - `sas_eh_abort_handler()`, `sas_eh_device_reset_handler()`, `sas_eh_target_reset_handler()`.
  - `sas_scsi_find_task()`: repeated abort/query loop deciding whether a task is done, aborted, still at LU, or needs stronger recovery.
  - `sas_recover_lu()` and `sas_recover_I_T()`: escalating TMF recovery.
  - `sas_eh_handle_sas_errors()` and `sas_scsi_recover_host()`: main host recovery loop; freezes task completion with `SAS_HA_FROZEN`, resolves pending commands, delegates SATA EH, handles queued directed resets, and retries while `eh_active` remains nonzero.
- Directed reset queueing: `sas_queue_reset()` enqueues LU or nexus resets onto `ha->eh_dev_q` and schedules SCSI EH.
- Device binding/config:
  - `sas_find_dev_by_rphy()`, `sas_target_alloc()`, `sas_target_destroy()`.
  - `sas_sdev_init()`, `sas_sdev_configure()`, `sas_change_queue_depth()`, `sas_ioctl()`, `sas_bios_param()`.
- Internal commands:
  - `sas_task_internal_done()`, `sas_task_internal_timedout()`.
  - `sas_execute_internal_abort()` and wrappers for single-device vs all-device abort.
  - `sas_execute_tmf()` plus SSP wrappers `sas_abort_task_set()`, `sas_clear_task_set()`, `sas_lu_reset()`, `sas_query_task()`, `sas_abort_task()`.
  - `sas_task_abort()`: LLDD-to-upper-layer abort notification; special-cases libsas internal tasks and SATA tasks.
- Firmware-based address request: `sas_request_addr()` loads firmware blob `"sas_addr"` and parses hex into a SAS address.

Dependencies:
- LLDD domain callbacks are pervasive: execute, abort, query, various resets, clear nexus, timeout hooks, TMF completion hooks.
- libata for SATA queueing, EH, queue-depth, and ioctl handling.
- SCSI EH/core helpers: `scsi_eh_finish_cmd()`, `scsi_eh_get_sense()`, `scsi_eh_ready_devs()`, `scsi_schedule_eh()`.

Integration role:
- This is the command/control-plane core for SAS I/O. It sits between SCSI midlayer semantics and LLDD transport execution, including the full recovery escalation ladder.

Risks:
- Error handling is deliberately complex and stateful; correctness depends on `host_scribble`, `task_state_flags`, `SAS_HA_FROZEN`, and device/port lifetime staying coherent.
- `sas_scsi_find_task()` retries abort/query up to five times with no backoff.
- TMF/internal-abort code uses timers/completions and can return mixed transport/TMF errno-style results; callers need to distinguish them.
- `sas_request_addr()` accepts a short firmware file as long as `fw->size >= 16`; parsing length is based on `strnlen()` over firmware data, so malformed content handling depends on `hex2bin()`.

Study notes:
- Read this as three layers: normal I/O, SCSI EH escalation, and internal management commands.
- The SATA split is consistent throughout: many public entry points branch early to libata behavior.
