# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pmu.h

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pmu.h`
- Purpose: PMU registration declaration with `CONFIG_PERF_EVENTS` stub.
- Important symbols: `xe_pmu_register(struct xe_pmu *)`.
- Dependencies/integration: called during device bring-up if perf is enabled.
- Risks/study notes: VF devices short-circuit in implementation, not in this header.
