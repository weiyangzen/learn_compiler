# Research: sources/bpf-next/tools/perf/util/pmus.h

Source group: `group-004558-5dc18739747e`
Grouped report: `Docs/researches/groups/group-004558-5dc18739747e_research.md`

## `sources/bpf-next/tools/perf/util/pmus.h`
Thin public header for PMU registry operations. It exports scanning/finding APIs, raw/event printing entry points, extended-type support queries, and a few test helpers (`perf_pmus__add_test_pmu`, `perf_pmus__fake_pmu`). Integration role: callers that do not need `struct perf_pmu` internals can stay at this layer and treat PMUs as a discoverable global set. Study notes: the split between `pmu.h` and `pmus.h` is conceptual as well as organizational: `pmu.h` is about one PMU, `pmus.h` is about the registry.
