# Research: sources/bpf-next/drivers/s390/scsi/zfcp_erp.c

Source group: `group-003164-557cc8d97ce5`
Grouped report: `Docs/researches/groups/group-003164-557cc8d97ce5_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_erp.c`
- Purpose: implements the driver’s error recovery engine: enqueueing, dependency escalation, retry limits, asynchronous execution, and success/failure follow-up for adapter/port/LUN recovery.
- Important symbols/configuration: `ZFCP_MAX_ERPS == 3` caps retries before an object is marked `ERP_FAILED`; local ERP-only flags (`TIMEDOUT`, `CLOSE_ONLY`, `DISMISSED`, `LOWMEM`, `NO_REF`) refine behavior beyond the common status bits; the ready/running lists on `zfcp_adapter` are the ERP scheduler queues.
- Important flow: `zfcp_erp_action_enqueue()` computes the required action from the requested one, rejects impossible/redundant work, sets `ERP_PENDING`, and traces it; `zfcp_erp_thread()` drains `erp_ready_head`; `zfcp_erp_strategy()` moves one action through close/open state machines and handles memory pressure, dismissals, timeouts, retries, follow-up child recovery, and cleanup.
- Dependencies: tightly coupled to `zfcp_def.h` state, `zfcp_ext.h` exports, `zfcp_reqlist` for in-flight FSF lookup, `zfcp_diag.h` indirectly via adapter bring-up, and many external helpers (`zfcp_fsf_*`, `zfcp_fc_*`, `zfcp_scsi_*`, DBF tracing).
- Integration role: this is the control-plane coordinator. FSF handlers signal ERP via `zfcp_erp_notify()`, QDIO/FSF errors trigger reopen/shutdown helpers, and FC discovery/revalidation work items eventually feed back into ERP reopen paths.
- Risks: concurrency is nontrivial across `erp_lock`, `port_list_lock`, SCSI `host_lock`, request-list lock, timers, and refcounted device lifetimes; state changes during a running ERP can cause follow-up reopen actions (`ersscg*` paths); `NO_REF` is a deliberate escape hatch for shutdown of deleting SCSI devices and must only be used when the caller waits for completion.
- Study notes: the strategy helpers are easiest read by object level: adapter (`*_strategy_open/close`), forced port, normal port, LUN; DBF tags such as `ersfs_*`, `ersff_*`, `ersscg*`, `ertru_*` are a compact breadcrumb trail for replaying recovery decisions.
