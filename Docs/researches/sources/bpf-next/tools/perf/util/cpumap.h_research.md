# Research: sources/bpf-next/tools/perf/util/cpumap.h

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/cpumap.h`
- Purpose: public API for CPU maps and aggregation identifiers.
- Important symbols/config: `struct aggr_cpu_id`, `struct cpu_aggr_map`, aggregation constructors (`aggr_cpu_id__socket/die/cluster/core/cpu/node/global`), and map creation/printing helpers.
- Dependencies: `perf/cpumap.h`, stdio, `bool`.
- Integration role: shared contract between perf stat aggregation logic, topology helpers, and perf.data CPU map decoding.
- Risks: “empty” aggregation is represented by all `-1` fields and must be handled explicitly by callers.
- Study notes: `cpu_map__is_dummy` documents the special `-1` single-entry map used for pid-scoped events.
