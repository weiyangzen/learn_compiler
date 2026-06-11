# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc_sm.c

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_sm.c`
Purpose: generic state-machine executor utilities used by domains, nports, and nodes.

Important symbols/configuration: `efc_sm_post_event()` dispatches directly to `ctx->current_state`; `efc_sm_transition()` issues EXIT/ENTER or REENTER; `efc_sm_event_name()` maps enum values via `EFC_SM_EVENT_NAME`.

Dependencies/integration: depends on `efc_sm.h` and is used pervasively across libefc.

Risks/study notes: the framework is intentionally minimal; no queueing, no deferred execution, no locking. Correctness therefore depends on callers serializing access with `efc->lock` or per-object rules.
