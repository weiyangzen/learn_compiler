# Research: sources/bpf-next/tools/perf/util/metricgroup.h

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/metricgroup.h`
- Purpose: public interface and data model for metric-group handling.
- Important symbols: `struct metric_event` (RB-tree node keyed by `evsel`), `struct metric_ref` (referenced metric metadata), `struct metric_expr` (render-time metric expression plus event/ref arrays), and APIs such as `metricgroup__parse_groups`, `metricgroup__for_each_metric`, `metricgroup__copy_metric_events`.
- Dependencies/integration: depends on `pmu-events/pmu-events.h` table types and forward declarations from `evlist`, `evsel`, `rblist`, and `cgroup`.
- Risks/study notes: `metric_events` and `metric_refs` are NULL-terminated arrays, so callers must preserve terminators; `metric_expr` stores borrowed `const char *` strings for many fields, so provenance matters.
