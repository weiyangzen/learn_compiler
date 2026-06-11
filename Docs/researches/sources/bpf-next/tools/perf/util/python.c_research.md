# Research: sources/bpf-next/tools/perf/util/python.c

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/python.c`
- Purpose: CPython extension module `perf` exposing perf event records, CPU/thread maps, PMUs, evsels/evlists, count values, metric parsing/computation, and selected tracepoint raw-field access.
- Important symbols: Python wrapper types `pyrf_event`, `pyrf_cpu_map`, `pyrf_thread_map`, `pyrf_pmu`, `pyrf_pmu_iterator`, `pyrf_counts_values`, `pyrf_evsel`, `pyrf_evlist`; module methods `tracepoint`, `parse_events`, `parse_metrics`, `pmus`, `metrics`; event decoding path `pyrf_evlist__read_on_cpu()` and counter/metric helpers `evsel__ensure_counts()` and `prepare_metric()`.
- Dependencies/config: large dependency surface on Python C API, perf core types (`evsel`, `evlist`, PMUs, metricgroup, expr), and optional `HAVE_LIBTRACEEVENT` for dynamic tracepoint field attribute lookup on sample events.
- Integration role: scripting/bindings layer letting Python create/select/open perf events, poll mmaps, read counters, parse perf event strings/metrics, and inspect emitted records as Python objects.
- Risks: wrappers often mirror internal perf object lifetimes closely; several constructors clone or reference globally owned objects without deep isolation; `pyrf_event__new()` assumes supported event types and a fixed in-object `union perf_event` size; `counts_values.values` setter does not bounds-check against the fixed 5-slot array beyond Python list length iteration.
- Study notes: tracepoint fields are surfaced lazily via `sample_event.__getattr__`; `pyrf_evlist__from_evlist()` does substantial pointer remapping so cloned metric groups still reference cloned evsels instead of originals.
