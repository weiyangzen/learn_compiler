# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pmu_types.h

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pmu_types.h`
- Purpose: PMU state container definition.
- Important symbols: `struct xe_pmu { base, registered, name, supported_events }`, `XE_PMU_MAX_GT`.
- Dependencies/integration: embedded in `xe_device`, consumed by PMU registration and event handling.
- Risks/study notes: supported events are a bitmap keyed by small event IDs; visibility helpers assume that encoding.
