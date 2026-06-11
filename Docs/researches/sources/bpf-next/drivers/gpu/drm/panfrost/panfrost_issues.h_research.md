# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_issues.h

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_issues.h`
- Purpose: Catalog of hardware errata the driver actively cares about, plus per-model/per-revision issue masks.
- Important symbols/config: `enum panfrost_hw_issue` names scheduler/MMU/cache/power/protected-mode problems; macros like `hw_issues_t760_r0p1` and `hw_issues_g57_r0p0` feed runtime matching; `panfrost_has_hw_issue()` is the query helper.
- Dependencies/integration/risks/study: paired with `panfrost_features.h` and consumed widely in GPU/JM/MMU code; study this file alongside the quirk branches to understand why certain resets, stops, or config bits exist.
