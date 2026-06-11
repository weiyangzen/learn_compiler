# Research: sources/bpf-next/tools/perf/tests/evsel-roundtrip-name.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/evsel-roundtrip-name.c`
- Purpose: ensures that parsed event names round-trip through `evsel__name()` for hardware, software, and cache events.
- Important symbols/config: `perf_evsel__name_array_test()` handles fixed-name arrays; `perf_evsel__roundtrip_cache_name_test()` enumerates cache type/op/result combinations and uses `__evsel__hw_cache_type_op_res_name()`.
- Dependencies/integration: relies on `parse_event()`, `evlist`, and evsel name-formatting helpers.
- Risks/study notes: cache-event parse failures are treated as “possibly unsupported PMU” and skipped within that loop, so the test mixes parser validation with platform capability probing.
