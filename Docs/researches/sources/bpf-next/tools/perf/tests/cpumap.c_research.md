# Research: sources/bpf-next/tools/perf/tests/cpumap.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/cpumap.c`
- Purpose: tests CPU-map synthesis, string formatting, merge, intersection, and equality semantics.
- Important symbols/config: `process_event_mask`, `process_event_cpus`, and `process_event_range_cpus` validate the different serialized CPU-map encodings; helpers cover `perf_cpu_map__merge`, `perf_cpu_map__intersect`, and `perf_cpu_map__equal`.
- Dependencies/integration: relies on synthetic perf CPU-map events and the perf CPU-map API.
- Risks/study notes: tests also verify refcount behavior after merge/intersect, so this is a good compact map-API reference rather than only a formatting test.
