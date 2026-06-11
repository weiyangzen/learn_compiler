# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_exec_queue_types.h

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_exec_queue_types.h`
Purpose: GuC-specific per-`xe_exec_queue` state container. Important symbols: scheduler state (`sched`, `entity`), static scheduler messages (`static_msgs[MAX_STATIC_MSG_TYPE]`), async destruction worker, GuC queue bookkeeping (`wqi_head`, `wqi_tail`, `id`), suspend coordination, and VF migration recovery flags (`needs_cleanup`, `needs_suspend`, `needs_resume`). Dependencies/integration: ties exec queues to the Xe GPU scheduler and dma-fence/RCU lifetime rules. Risks/study notes: this header is pure state definition, but the comments show it is on the migration/recovery path, so flag transitions and async destruction ordering are likely critical in the implementation elsewhere.
