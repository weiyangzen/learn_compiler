# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_throttle.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_throttle.h`
- Purpose: declares GT throttle sysfs init and raw reason-bit query helper.
- Important symbols: `xe_gt_throttle_init()`, `xe_gt_throttle_get_limit_reasons()`.
- Dependencies/integration: used by GT init/sysfs setup and any internal status consumer.
- Risks/study notes: minimal API; details are entirely in the `.c`.
