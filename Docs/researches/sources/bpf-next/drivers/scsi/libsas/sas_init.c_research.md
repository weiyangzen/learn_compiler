# Research: sources/bpf-next/drivers/scsi/libsas/sas_init.c

Source group: `group-003219-f24d7c81355f`
Grouped report: `Docs/researches/groups/group-003219-f24d7c81355f_research.md`

## `sources/bpf-next/drivers/scsi/libsas/sas_init.c`
Purpose: core libsas transport initialization and host-adapter lifecycle glue. It allocates task/event caches, registers/unregisters SAS host adapters, wires transport callbacks, manages suspend/resume, and exposes PHY control helpers to the SCSI transport layer.

Important symbols/configuration:
- `sas_task_cache`, `sas_event_cache`: slab caches created in `sas_class_init()`.
- `sas_alloc_task()`, `sas_alloc_slow_task()`, `sas_free_task()`: task object lifecycle; slow tasks add timer/completion state for blocking internal/TMF flows.
- `sas_hash_addr()`: 24-bit polynomial hash of an 8-byte SAS address, stored in `sas_ha->hashed_sas_addr`.
- `sas_register_ha()` / `sas_unregister_ha()`: initialize host locks/queues/lists, register phys and ports, allocate ordered workqueues `event_q` and `disco_q`, and tear them down with rollback labels.
- `sas_disable_events()`: clears `SAS_HA_REGISTERED` under `drain_mutex` and drains queued work.
- PHY operations: `sas_get_linkerrors()`, `sas_phy_enable()`, `sas_phy_reset()`, `sas_set_phy_speed()`, with local PHYs delegated to LLDD `lldd_control_phy()` and remote PHYs to SMP helpers.
- Resume/suspend: `sas_prep_resume_ha()`, `_sas_resume_ha()`, `sas_suspend_ha()`. Resume waits up to 25s for suspended phys, unblocks SCSI requests, drains deferred work, and injects expander broadcast events.
- Transport callback table `sft`: binds queue-based PHY reset/enable, setup/release, speed setting, link-error collection, and SMP handling.
- Sysfs attribute `dev_attr_phy_event_threshold`: runtime event burst threshold, clamped to `>= 32`.
- `sas_domain_attach_transport()`: attaches SAS transport template and installs LLDD domain callbacks.

Dependencies:
- SCSI transport/core: `scsi_transport_sas`, `Scsi_Host`, `sas_phy`, `sas_rphy`.
- Internal libsas helpers from `sas_internal.h` / `scsi_sas_internal.h`: phys/ports registration, draining, event queueing, deferred work.
- libata hooks: `sas_ata_schedule_reset()`, `sas_ata_wait_eh()` for SATA-aware reset routing.
- PM runtime: queue-based PHY ops bracket work with `pm_runtime_get_sync()` / `put_sync()`.

Integration role:
- This is the central bridge between LLDD implementations and generic SAS transport behavior. LLDDs provide `sas_domain_function_template`; this file wraps them with transport-visible behavior, serialized workqueue execution, and lifecycle coordination.

Risks:
- `pm_runtime_get_sync()` return values are ignored in `queue_phy_reset()` / `queue_phy_enable()`.
- `sas_set_phy_speed()` mutates caller-provided `rates` in place while clamping.
- Event shutdown logic depends on LLDD supporting `lldd_control_phy`; otherwise bursty PHYs stop accepting new events with only a warning.
- Resume path races are explicitly tolerated, but correctness depends on later event processing and timeout handling.

Study notes:
- Read this together with `sas_phy.c` and `sas_port.c`: this file defines policy and queueing, those files implement event consequences.
- The local-vs-remote PHY split is important: local control uses LLDD hooks, remote control uses SMP topology traversal.
