# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_execlist_types.h

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_execlist_types.h`
Purpose: types for execlist ports and execlist-backed exec queues. Important symbols: `struct xe_execlist_port` with per-priority active lists, `last_ctx_id`, fallback timer, scratch `lrc`; `struct xe_execlist_exec_queue` with DRM scheduler/entity and active-list bookkeeping. Dependencies/integration: extends generic exec queues for the execlist backend. Risks/study notes: `active_priority` uses `XE_EXEC_QUEUE_PRIORITY_UNSET` as an internal sentinel; lifetime of `destroy_async` is backend-managed.
