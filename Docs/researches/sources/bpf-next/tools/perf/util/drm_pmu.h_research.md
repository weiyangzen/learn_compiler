# Research: sources/bpf-next/tools/perf/util/drm_pmu.h

Source group: `group-004550-754b3e0f2853`
Grouped report: `Docs/researches/groups/group-004550-754b3e0f2853_research.md`

## `sources/bpf-next/tools/perf/util/drm_pmu.h`
- Purpose: declarations for the DRM pseudo-PMU implementation.
- Key pieces: exposes PMU identification, event enumeration/configuration, global discovery, and evsel open/read hooks.
- Dependencies/integration: plugs into generic perf PMU and event-parser infrastructure via `pmu.h`.
- Risks/study notes: the “open” path is effectively a stub because values are gathered by later `/proc` reads, so callers should not expect kernel perf fd semantics.
