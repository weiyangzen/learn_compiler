# Research: sources/bpf-next/tools/perf/util/tool_pmu.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/tool_pmu.c`
Implements the synthetic “tool” PMU, exposing software-derived counters such as `duration_time`, user/system CPU time, topology counts, SMT, persistent-memory presence, TSC frequency, and targeting metadata. Important symbols are the event name table, `tool_pmu__read_event`, `evsel__tool_pmu_prepare_open/open/read`, and `tool_pmu__new`. Dependencies include topology, `/proc/stat` and `/proc/<pid>/stat` parsing, cpu maps, cgroups, counts accumulation, and architecture-specific weak hooks for slots/TSC. Risks are platform-conditionals and semantic quirks: some events only exist on first cpu/thread slot, sampling is explicitly rejected, and `/proc` field parsing is brittle by definition.
