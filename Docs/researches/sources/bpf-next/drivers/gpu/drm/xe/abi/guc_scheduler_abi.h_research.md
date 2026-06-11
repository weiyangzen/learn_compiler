# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/guc_scheduler_abi.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_scheduler_abi.h`
Provides shared scheduler-facing constants for engine classes, priorities, context-registration flags, scheduler-group limits, and `struct guc_sched_group`. Important symbols include `GUC_*_CLASS`, `GUC_MAX_ENGINE_CLASSES`, `GUC_CLIENT_PRIORITY_*`, `GUC_CONTEXT_*`, and `GUC_MAX_SCHED_GROUPS`; it depends only on `<linux/types.h>`. Integration role is common vocabulary reused by scheduler and KLV ABIs; risk is that many arrays are sized to `16` classes even though only a smaller subset is currently named.
