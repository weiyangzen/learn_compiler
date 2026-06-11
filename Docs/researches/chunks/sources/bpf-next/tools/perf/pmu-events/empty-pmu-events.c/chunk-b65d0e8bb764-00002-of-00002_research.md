## `sources/bpf-next/tools/perf/pmu-events/empty-pmu-events.c`

This chunk is generated/static perf PMU event-table implementation data plus lookup helpers. The visible table content is mostly compacted event and metric metadata encoded as offsets into `big_c_string`; each `struct compact_pmu_event` entry stores an offset, with the original decoded fields shown in comments.

Purpose: provide perf with built-in PMU event and metric tables for `common`, `testarch/testcpu`, and a test system event table. The common events cover legacy hardware/cache aliases, software events, and perf tool pseudo-events. Test tables cover synthetic core, uncore, and system PMU entries.

Important symbols and configuration:
- `pmu_events__common_default_core`, `pmu_events__common_software`, `pmu_events__common_tool`: compact event arrays for common PMUs.
- `pmu_metrics__common_default_core`: built-in default metrics such as `CPUs_utilized`, `IPC`-style rates, cache/TLB miss rates, branch miss rate, and stall metrics.
- `pmu_events__test_soc_cpu*`, `pmu_metrics__test_soc_cpu_default_core`: test architecture CPU event/metric tables, including deliberately tricky names like hyphenated uncore events and recursive metrics (`M1`, `M2`, `M3`) likely used by tests.
- `pmu_events__test_soc_sys*`: system-level uncore PMU tables with `compat` patterns such as `v8`, `0x01`, and regex-like strings.
- `pmu_events_map`: maps `"common"/"common"` and `"testarch"/"testcpu"` to event and metric tables, terminated by null fields.
- `pmu_sys_event_tables`: maps named system event tables, currently `pmu_events__test_soc_sys`.
- `metricgroups`: empty in this generated file, so `describe_metricgroup()` always returns `NULL`.

Core implementation:
- `decompress_event()` decodes one compact event from `big_c_string` into `struct pmu_event`, walking NUL-separated fields in fixed order: `name`, `topic`, `desc`, `event`, `compat`, `deprecated`, `perpkg`, `unit`, retirement latency fields, and `long_desc`.
- `decompress_metric()` similarly decodes `struct pmu_metric`: `metric_name`, `metric_group`, `metric_expr`, `metric_threshold`, descriptions, `unit`, `compat`, grouping/default flags, and numeric mode flags.
- `pmu_events_table__for_each_event()` and `pmu_metrics_table__for_each_metric()` iterate table entries and call user-supplied callbacks.
- `pmu_events_table__find_event()` and `pmu_metrics_table__find_metric()` search sorted compact arrays with binary search. Event matching uses `strcasecmp`; metric matching uses case-sensitive `strcmp`.
- `map_for_cpu()` caches CPU-to-map and cpuid-to-map lookups using static state and `get_cpuid_allow_env_override()`.
- `map_for_pmu()` special-cases PMUs whose name matches common PMU names, otherwise chooses the minimum CPU from `pmu->cpus`.
- Public lookup APIs include `perf_pmu__find_events_table()`, `perf_pmu__default_core_events_table()`, `pmu_metrics_table__find()`, `pmu_metrics_table__default()`, `find_core_events_table()`, `find_core_metrics_table()`, and system-table find/iterate helpers.

Dependencies visible in the chunk:
- Relies on generated `big_c_string`, `struct compact_pmu_event`, `struct pmu_table_entry`, `struct pmu_event`, `struct pmu_metric`, and constants like `ARRAY_SIZE`, `PMU_EVENTS__NOT_FOUND`, and `PMU_METRICS__NOT_FOUND`.
- Integrates with perf PMU matching via `struct perf_pmu`, `perf_pmu__name_wildcard_match()`, `perf_cpu_map__min()`, `get_cpuid_allow_env_override()`, and `strcmp_cpuid_str()`.
- Uses standard string/memory behavior: `strcmp`, `strcasecmp`, and `free`.

Risks and gotchas:
- Binary search assumes each PMU entry array is sorted by decoded event or metric name according to the same comparison used at lookup time. If generator ordering changes, lookups silently fail.
- `decompress_event()` and `decompress_metric()` trust the compact string layout completely; malformed offsets or missing NUL separators would cause incorrect field decoding or out-of-bounds reads.
- Static caches in `map_for_cpu()` are not obviously synchronized; concurrent callers could race on `last_result` and `last_map_search`.
- `pmu_events_table__num_events()` calls `perf_pmu__name_wildcard_match(pmu, pmu_name)` without the null-`pmu` guard used elsewhere, so callers must understand whether that helper accepts `NULL`.
- `pmu_metrics_table__find_metric()` returns `0` for a null table, unlike event find which returns `PMU_EVENTS__NOT_FOUND`; this is a behavioral asymmetry to notice when reading callers.
- Metric expressions include escaped event names and conditional expressions; they are data consumed by perf’s metric parser, not C expressions.

Study notes:
- Treat this as generated ABI-adjacent data: the exact field order in decompression must match the generator and the struct definitions.
- The comments beside compact offsets are the easiest way to study the encoded records, but runtime logic only uses offsets into `big_c_string`.
- Common PMU tables provide fallback/default events; architecture-specific and system tables are selected through cpuid or explicit system-table names.
- Test entries exercise PMU-name matching, compatibility strings, uncore naming, hyphen handling, metric dependency graphs, and invalid/recursive metric cases.
