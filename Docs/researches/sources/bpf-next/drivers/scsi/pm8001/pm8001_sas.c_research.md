# Research: sources/bpf-next/drivers/scsi/pm8001/pm8001_sas.c

Source group: `group-003251-955e92ccd80a`
Grouped report: `Docs/researches/groups/group-003251-955e92ccd80a_research.md`

## `sources/bpf-next/drivers/scsi/pm8001/pm8001_sas.c`

Purpose: libsas-facing operational layer. It handles task submission, CCB/tag lifecycle, device discovery/removal notifications, PHY control, error handling, resets/aborts, and some debugging/trace support for in-flight commands.

Important symbols/configuration:
- Tag management: `pm8001_tag_alloc()`, `pm8001_tag_free()`, `pm8001_find_tag()`. Reserved tags come from a bitmap for non-block-layer-tagged operations.
- DMA helper: `pm8001_mem_alloc()` over-allocates coherent memory and returns aligned physical/virtual addresses for firmware-visible buffers.
- Task dispatch path: `pm8001_queue_command()` -> `pm8001_ccb_alloc()` -> `pm8001_deliver_command()` -> protocol-specific prep (`smp_req`, `ssp_io_req`, `ssp_tm_req`, `sata_req`, `task_abort`).
- Completion cleanup: `pm8001_ccb_task_free()` unmaps DMA and clears CCB/task association.
- Discovery/device state: `pm8001_dev_found_notify()` allocates a `pm8001_device`, records topology info (`attached_phy`), and sends `reg_dev_req`; `pm8001_dev_gone_notify()` aborts running work, deregisters, and frees device state.
- PHY control: `pm8001_phy_control()` handles link-rate changes, resets, disable, and event-counter reads; it contains chip-specific BAR4 shifting for `chip_8001`.
- EH paths: `pm8001_abort_task()`, `pm8001_lu_reset()`, `pm8001_I_T_nexus_reset()`, `pm8001_I_T_nexus_event_handler()`, `pm8001_query_task()`, `pm8001_open_reject_retry()`.

Dependencies:
- Directly depends on libsas object model: `sas_task`, `domain_device`, `asd_sas_phy`, `sas_phy_reset`, `sas_execute_internal_abort_*`, `sas_register_ha`-driven callbacks.
- Uses ATA/libata fields for STP/SATA tasks via `ata_queued_cmd`.
- Hardware actions are entirely delegated through `PM8001_CHIP_DISP`.

Integration role:
- This is the driver’s runtime command/data plane between libsas and firmware.
- It translates SAS/SATA/SMP/TMF requests into controller-specific outbound requests, maintains per-device running counts, and coordinates teardown/recovery with libsas.
- It also provides host PHY management and port association used during discovery and recovery.

Risks:
- Locking is subtle: `pm8001_queue_command()` holds `pm8001_ha->lock` across substantial work and temporarily drops/reacquires it for ATA error completion paths.
- `pm8001_abort_task()` has protocol- and chip-specific branching, with stack-local `slow_task` attached to `task->slow_task`; lifetime/race correctness depends on tight ordering.
- Several paths wait synchronously on completions (`wait_for_completion*`, `msleep`), making hang behavior sensitive to missing firmware responses.
- `pm8001_dev_gone_notify()` busy-waits on `running_req` after triggering internal aborts.
- `pm8001_open_reject_retry()` manually scans the whole CCB array and validates device-pointer provenance; that indicates previous races or stale-pointer concerns.
- `pm8001_query_task()` logs via `pr_err` unconditionally at the end, unlike the rest of the driver’s gated logging.

Study notes:
- The key conceptual bridge is `pm8001_device`: firmware talks in device IDs, while libsas talks in topology objects.
- Compare task protocols in `pm8001_deliver_command()` with the dispatch table in the header to see the full protocol surface.
- Error handling is controller/transport aware: SATA/STP recovery differs materially from SSP/SMP.
