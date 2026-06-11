# Research: sources/bpf-next/tools/perf/util/drm_pmu.c

Source group: `group-004550-754b3e0f2853`
Grouped report: `Docs/researches/groups/group-004550-754b3e0f2853_research.md`

## `sources/bpf-next/tools/perf/util/drm_pmu.c`
- Purpose: synthesizes perf PMUs from DRM fdinfo usage stats so GPU client metrics can be enumerated and sampled like events.
- Key pieces: `struct drm_pmu` owns a `perf_pmu` plus discovered `drm_pmu_event`s; `perf_pmus__read_drm_pmus()` walks `/proc/*/fdinfo`; `drm_pmu__for_each_event()`, `drm_pmu__config_terms()`, and `evsel__drm_pmu_read()` implement enumeration, parser binding, and reads.
- Dependencies/integration: tied to perf PMU/event parsing, `/proc` scanning, `api/io`, thread maps, and DRM fdinfo text conventions documented by the kernel.
- Risks/study notes: reads are text-parsing snapshots, not kernel perf counters; discovery/read cost scales with `/proc` traversal; visible bugs include `drm-total-cycles-*` being classified as `BYTES` instead of `CYCLES`, and `add_drm_pmu()` calling `zfree(&drm)` on an uninitialized local in the type-overflow path.
