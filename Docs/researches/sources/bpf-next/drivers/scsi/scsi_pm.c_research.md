# Research: sources/bpf-next/drivers/scsi/scsi_pm.c

Source group: `group-003274-f4e9714274af`
Grouped report: `Docs/researches/groups/group-003274-f4e9714274af_research.md`

## `sources/bpf-next/drivers/scsi/scsi_pm.c`
- Purpose: provides SCSI bus power-management glue for both system sleep and runtime PM.
- Important symbols: `scsi_bus_pm_ops`; sleep helpers `scsi_bus_suspend_common()` / `scsi_bus_resume_common()`; runtime hooks `scsi_runtime_suspend()`, `scsi_runtime_resume()`, `scsi_runtime_idle()`; exported autopm helpers for device/host and non-exported target helpers.
- Dependencies: uses PM core callbacks from the bound driver (`dev->driver->pm`), block-layer runtime PM helpers like `blk_pre_runtime_suspend()`, and SCSI helpers such as `scsi_device_quiesce()`, `scsi_device_resume()`, and `scsi_complete_async_scans()`.
- Integration role: `scsi_sysfs.c` installs `scsi_bus_pm_ops` onto `scsi_bus_type`, so every SCSI device on that bus inherits these suspend/resume behaviors.
- Risks/study notes: host/target runtime hooks are marked as future extension points only; `scsi_autopm_get_*()` normalizes `-EACCES` to success, so callers must understand that “PM unavailable” is treated as non-fatal rather than propagated.
