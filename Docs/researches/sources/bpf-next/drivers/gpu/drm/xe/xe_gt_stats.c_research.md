# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_stats.c

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_stats.c`
- Purpose: GT statistics collection/printing/clearing using per-CPU counters.
- Important symbols: `xe_gt_stats_init()`, `xe_gt_stats_incr()`, `xe_gt_stats_print_info()`, `xe_gt_stats_clear()`, and the `stat_description[]` table mapping enum IDs to user-visible names.
- Dependencies/integration: uses `alloc_percpu`, `this_cpu_add`, and drm-managed cleanup; printed through `drm_printer`.
- Risks: `xe_gt_stats_clear()` is explicitly racy if stats are updated concurrently; invalid stat IDs are silently ignored in `xe_gt_stats_incr()`.
- Study notes: this is performance-oriented observability plumbing, not SR-IOV-specific despite living in GT code near it.
