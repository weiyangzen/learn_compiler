# Research: sources/bpf-next/drivers/scsi/scsi_scan.c

Source group: `group-003274-f4e9714274af`
Grouped report: `Docs/researches/groups/group-003274-f4e9714274af_research.md`

## `sources/bpf-next/drivers/scsi/scsi_scan.c`
- Purpose: core SCSI discovery pipeline for targets and LUNs, including synchronous/asynchronous host scans, REPORT LUNS scanning, sequential fallback scanning, device allocation, and limited rescan/resume helpers.
- Important symbols/configuration: module params `max_luns`, `scan` (`sync`, `async`, `manual`, `none`), and `inq_timeout`; async infrastructure `scanning_hosts` and `async_scan_data`; main flows `scsi_scan_host()`, `scsi_scan_target()`, `scsi_scan_host_selected()`, `__scsi_add_device()`.
- Dependencies: block MQ queue allocation and queue limits, runtime PM helpers from `scsi_pm.c`, sysfs creation/removal from `scsi_sysfs.c`, blacklist/device-quirk lookup, transport callbacks (`target_alloc`, `sdev_init`, `sdev_configure`, `user_scan`), and command execution helpers for `INQUIRY` and `REPORT LUNS`.
- Integration role: this file is the subsystem’s discovery engine. It allocates `scsi_target` / `scsi_device`, probes with `INQUIRY`, applies blacklist flags, configures queues, optionally adds devices to sysfs immediately or defers publication until async scanning completes.
- Risks: a lot of behavior depends on device quirks (`BLIST_*`), transport callbacks, and current `scan` mode. The code carefully handles dying targets, short inquiry data, pseudo devices, and async ordering, but these are all subtle lifetime/visibility edges.
- Study notes: follow the call chain `scsi_scan_host()` -> `do_scsi_scan_host()` -> `scsi_scan_host_selected()` / `__scsi_scan_target()` -> `scsi_probe_and_add_lun()` -> `scsi_probe_lun()` + `scsi_add_lun()`. That path captures most subsystem policy.
