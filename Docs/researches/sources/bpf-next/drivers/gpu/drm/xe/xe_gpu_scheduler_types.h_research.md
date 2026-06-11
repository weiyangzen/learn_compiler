# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gpu_scheduler_types.h

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gpu_scheduler_types.h`
Purpose: type definitions for the Xe scheduler message abstraction and wrapper scheduler object. Important symbols: `struct xe_sched_msg`, `struct xe_sched_backend_ops`, `struct xe_gpu_scheduler`, plus aliases `xe_sched_entity` and `xe_sched_policy`. Dependencies/integration: embeds `struct drm_gpu_scheduler` and augments it with a backend-defined message-processing path. Risks/study notes: `xe_sched_msg.private_data`/`opcode` are deliberately backend-opaque, so meaning is entirely defined by scheduler backend users elsewhere.
