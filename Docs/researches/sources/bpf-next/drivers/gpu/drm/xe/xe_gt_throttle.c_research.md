# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_throttle.c

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_throttle.c`
- Purpose: exposes GT throttling state and reasons through sysfs under `freq*/throttle/`.
- Important symbols: `xe_gt_throttle_get_limit_reasons()` reads platform-specific MMIO reason registers/masks; `reason_show()` and `reasons_show()` expose per-reason and aggregated status; platform-specific attribute groups differ for Crescent Island.
- Dependencies/integration: depends on GT sysfs hierarchy, runtime PM, MMIO register definitions, and platform ID/version checks.
- Risks: attribute enumeration in `reasons_show()` assumes all meaningful masks are represented in the chosen group; unknown reason bits trigger a one-time DRM warning; status uses `U32_MAX` mask as a special case.
- Study notes: this is a good example of sysfs attribute-group selection by platform. The aggregated `reasons` file is designed to avoid races relative to reading `status` plus per-reason files separately.
