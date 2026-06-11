# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_relay_types.h

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_relay_types.h`
Purpose: state container for relay transport internals. Important symbols: spinlock, worker, pending/incoming lists, mempool, last RID, and ratelimit state. Dependencies/integration: this struct is filled by `xe_guc_relay_init()` and then shared across send/receive/workqueue paths. Risks/study notes: the single lock protects both pending replies and inbound queue state, so contention and ordering in the `.c` file matter for scalability and deadlock avoidance.
