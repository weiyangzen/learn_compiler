# Research: sources/bpf-next/drivers/scsi/hosts.c

Source group: `group-003206-3e64bb17fdb2`
Grouped report: `Docs/researches/groups/group-003206-3e64bb17fdb2_research.md`

## `sources/bpf-next/drivers/scsi/hosts.c`
- Purpose: SCSI core host lifecycle implementation. This file allocates `Scsi_Host` objects, publishes/removes them from device model and sysfs, manages state transitions, runtime PM setup, tag-set/workqueue lifetime, and host-wide command iteration helpers.
- Important symbols/configuration:
  - Module param `eh_deadline` feeds `shost_eh_deadline`, which is converted to jiffies in `scsi_host_alloc()` when the template has `eh_host_reset_handler`.
  - `shost_class` defines the `scsi_host` class; `host_index_ida` allocates stable host numbers.
  - Central lifecycle functions: `scsi_host_alloc()`, `scsi_add_host_with_dma()`, `scsi_remove_host()`, `scsi_host_get()`, `scsi_host_put()`.
  - State machine entry point is `scsi_host_set_state()`, enforcing legal transitions across `SHOST_CREATED/RUNNING/RECOVERY/CANCEL/...`.
- Dependencies and integration role:
  - This is midlayer infrastructure used by low-level drivers such as the Hisilicon driver above.
  - It ties together block-mq (`scsi_mq_setup_tags()`, busy iterators), runtime PM, sysfs/device core, procfs registration, transport templates, and the SCSI error-handler thread/workqueues.
- Key execution paths:
  - Allocation path: `scsi_host_alloc()` initializes defaults, IDs, device objects, EH thread, TMF workqueue, proc dir, and copies key limits from the host template.
  - Publish path: `scsi_add_host_with_dma()` validates queue settings, sets DMA limits, creates tags, enables runtime PM, adds the generic/class devices, optional workqueue, sysfs, pseudo device, and proc entries, then moves state to `SHOST_RUNNING`.
  - Removal path: `scsi_remove_host()` freezes scanning, transitions state toward cancel/delete, flushes TMF work, forgets devices, drops tag-set refs, unregisters devices, and tears down proc/sysfs exposure.
- Risks:
  - State management is strict; illegal transitions return `-EINVAL` and log an error, so driver ordering mistakes surface here.
  - `scsi_remove_host()` assumes callers have coordinated with ongoing I/O and recovery enough to permit tag-set draining and device teardown.
  - Workqueue use is optional; `scsi_queue_work()`/`scsi_flush_work()` explicitly warn and dump stack if a driver uses them without `create_work_queue`.
- Study notes:
  - For driver integration, the critical pair is `scsi_host_alloc()` plus `scsi_add_host_with_dma()` on bring-up, and `scsi_remove_host()` plus `scsi_host_put()` on teardown.
  - Host-wide command walkers are here: `scsi_host_busy()`, `scsi_host_complete_all_commands()`, and `scsi_host_busy_iter()`.
  - This file is the canonical source for `Scsi_Host` ownership and device-model lifetime rules; many low-level driver patterns depend on these guarantees.
