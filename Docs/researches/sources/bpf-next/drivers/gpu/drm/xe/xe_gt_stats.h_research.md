# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_stats.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_stats.h`
- Purpose: debugfs-gated GT stats API plus inline timing helpers.
- Important symbols: API functions compile to stubs when `CONFIG_DEBUG_FS` is off; `xe_gt_stats_ktime_us_delta()` and `xe_gt_stats_ktime_get()` compile out when stats are disabled.
- Dependencies/integration: used by callers wanting near-zero overhead when debugfs/stats are not enabled.
- Risks/study notes: only `init` and `incr` stubs are provided in the disabled branch here; print/clear are absent because callers are presumably debugfs-gated elsewhere.
