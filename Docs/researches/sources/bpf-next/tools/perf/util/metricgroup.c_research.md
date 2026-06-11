# Research: sources/bpf-next/tools/perf/util/metricgroup.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/metricgroup.c`
- Purpose: builds `perf stat` metric groups from PMU metric tables, resolves metric expressions and references, parses required events, and attaches `metric_expr` lists to `evlist->metric_events`.
- Important symbols: `metricgroup__lookup`, `metricgroup__for_each_metric`, `metricgroup__parse_groups`, `parse_groups`, `parse_ids`, `setup_metric_events`, `metric__new/__free`, `resolve_metric`, `add_metric`, `metricgroup__copy_metric_events`. Internal `struct metric` is the construction-time object; public runtime objects are `metric_event` and `metric_expr`.
- Dependencies/integration: heavily coupled to `expr` ID parsing, `pmu_metrics_table`, `perf_pmus`, `evlist/evsel`, parse-events (`__parse_events`), SMT/NMI-watchdog state, and tool PMU pseudo-events. It converts metric IDs into event strings with encoded `metric-id=` qualifiers so later lookup can map parsed evsels back to expression IDs.
- Risks/study notes: recursion detection is explicit but reference expansion is still complex; metric sharing/subset reuse depends on modifier/PMU equality and `expr__subset_of_ids`; group/no-group policy is influenced by watchdog/SMT constraints and may silently change event layout; many ownership transfers (`metric_refs`, `metric_events`, spliced evlists) make lifetime bugs a key review area.
