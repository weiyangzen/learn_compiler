# Research: sources/bpf-next/drivers/ata/libata-zpodd.c

Source group: `group-001045-d636ee36b559`
Grouped report: `Docs/researches/groups/group-001045-d636ee36b559_research.md`

## `sources/bpf-next/drivers/ata/libata-zpodd.c`
- Purpose: zero-power optical disk drive support for ATAPI devices with ACPI-assisted runtime wake/poweroff behavior.
- Important symbols/configuration: module parameter `zpodd_poweroff_delay` controls readiness dwell time before poweroff is allowed. `struct zpodd` stores mechanism type and PM state (`from_notify`, `zp_ready`, `last_ready`, `zp_sampled`, `powered_off`). Detection/setup is done by `zpodd_init()` using `zpodd_get_mech_type()`. Runtime flow uses `zpodd_on_suspend()`, `zpodd_zpready()`, `zpodd_enable_run_wake()`, `zpodd_disable_run_wake()`, and `zpodd_post_poweron()`. ACPI wake notifications are handled by `zpodd_wake_dev()`.
- Dependencies: ATAPI internal command execution via `ata_exec_internal()`, sense helpers `atapi_eh_tur()` / `atapi_eh_request_sense()`, SCSI disk event suppression APIs, ACPI notify and wake APIs, PM runtime, and PM QoS exposure.
- Integration role: optional feature layer attached to an `ata_device` via `dev->zpodd`. It augments suspend/resume behavior for supported optical drives and coordinates with ACPI/user eject events.
- Risks: feature detection is heuristic and based on removable-medium descriptors plus sense-code interpretation. Drawer vs slot behavior diverges, and the wake path depends on ACPI notification timing and PM core state. `zpready()` reuses `dev->sector_buf` for REQUEST SENSE data, so callers must respect existing internal-command assumptions.
- Study notes: the important control decision is that `zp_ready` is only latched after sustained readiness for `zpodd_poweroff_delay`. Power-on recovery intentionally re-enables disk events and may auto-eject drawer drives if wake came from user action.
