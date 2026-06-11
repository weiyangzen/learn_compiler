# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_exec_queue.h

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_exec_queue.h`
Purpose: public exec-queue API plus convenience predicates and fence helpers. Important symbols: create/destroy/ioctl declarations, `xe_exec_queue_get/put()`, `xe_exec_queue_is_parallel()`, multi-queue predicates, last-fence/TLB-invalidation helpers, `xe_exec_queue_idle_skip_suspend()`. Dependencies/integration: sits between generic queue users and `xe_exec_queue_types.h`/`xe_vm_types.h`. Risks/study notes: lock requirements for fence helpers are not encoded in types, only documented in implementation/comments.
