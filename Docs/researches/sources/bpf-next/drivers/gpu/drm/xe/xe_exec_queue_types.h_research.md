# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_exec_queue_types.h

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_exec_queue_types.h`
Purpose: structural definitions for exec queues, priorities, multi-queue groups, backend ops, and queue-local state. Important symbols/config: `enum xe_exec_queue_priority`, `enum xe_multi_queue_priority`, `struct xe_exec_queue_group`, `struct xe_exec_queue`, queue flags (`KERNEL`, `VM`, `MIGRATE`, `LOW_LATENCY`, etc.), `XE_MAX_JOB_COUNT_PER_EXEC_QUEUE`, `struct xe_exec_queue_ops`. Dependencies/integration: pulls in GPU scheduler, HW engine/fence/LRC types, and is the data contract between common queue code and submission backends. Risks/study notes: several fields have lock-specific semantics in comments (`last_fence`, `multi_queue.priority`, `lrc_lookup_lock`); queue object lifetime spans both userspace ID ownership and backend destruction, so refcount discipline is central.
