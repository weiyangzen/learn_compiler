# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_stats_types.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_stats_types.h`
- Purpose: defines GT stats counter IDs and per-CPU storage layout.
- Important symbols: large `enum xe_gt_stats_id` covering SVM faults/migration, LR queue events, and PRL counters; `struct xe_gt_stats` is cacheline-aligned.
- Dependencies/integration: enum indices match `stat_description[]` in the `.c`.
- Risks: adding/removing enum entries requires keeping description table synchronized.
- Study notes: the enum names reveal intended telemetry categories even without reading producer sites.
