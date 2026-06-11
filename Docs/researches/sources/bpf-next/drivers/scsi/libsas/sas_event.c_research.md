# Research: sources/bpf-next/drivers/scsi/libsas/sas_event.c

Source group: `group-003218-c25f33eab426`
Grouped report: `Docs/researches/groups/group-003218-c25f33eab426_research.md`

## `sources/bpf-next/drivers/scsi/libsas/sas_event.c`
- Purpose: generic libsas event/workqueue scheduling, drain/defer logic, and PHY/port event dispatch.
- Important symbols:
  - Queueing/drain control: `sas_queue_work()`, `sas_queue_deferred_work()`, `__sas_drain_work()`, `sas_drain_work()`.
  - Revalidation suppression during ATA EH: `sas_disable_revalidation()`, `sas_enable_revalidation()`.
  - Event entry points: `sas_notify_port_event()`, `sas_notify_phy_event()`.
  - Workers: `sas_port_event_worker()`, `sas_phy_event_worker()`.
- Dependencies/integration:
  - Uses host flags like `SAS_HA_REGISTERED`, `SAS_HA_DRAINING`, `SAS_HA_RESUMING`, `SAS_HA_ATA_EH_ACTIVE`.
  - Deferred work is replayed after drain/resume; revalidation completion is re-triggered via `PORTE_BROADCAST_RCVD`.
- Risks:
  - Event loss prevention depends on correct pending/defer list discipline and balanced `pm_runtime_get_noresume()` / `pm_runtime_put()`.
  - During resume, only “new phys during suspend” are deferred by `sas_defer_event()`, which is a subtle policy edge.
- Study notes:
  - This is plumbing, but it explains why discovery/revalidation can be postponed and later re-fired.
