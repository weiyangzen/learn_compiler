# Research: sources/bpf-next/tools/perf/util/hwmon_pmu.h

Source group: `group-004554-4ddbee2190d5`
Grouped report: `Docs/researches/groups/group-004554-4ddbee2190d5_research.md`

## `sources/bpf-next/tools/perf/util/hwmon_pmu.h`
- Purpose: public interface for perf’s hwmon PMU support, describing how sysfs hwmon files are recognized and exposed as PMU events.
- Important symbols: `enum hwmon_type`, `enum hwmon_item`, and `union hwmon_pmu_event_key` encode `<type><num>_<item>` filenames; comments note test exposure and endian-safety concerns for the bitfield key.
- Dependencies: `pmu.h`, `struct perf_event_attr`, parse-events types, `struct perf_thread_map`, and list handling from the wider perf util layer.
- Integration role: declares constructors/destructors (`hwmon_pmu__new`, `hwmon_pmu__exit`), event iteration/configuration helpers, discovery (`perf_pmus__read_hwmon_pmus`), and `evsel` open/read hooks for hwmon-backed events.
- Risks: `union hwmon_pmu_event_key` relies on bitfields and packing assumptions; filename parsing must stay aligned with kernel hwmon sysfs naming rules; API surface is broad but implementation is elsewhere.
- Study notes: start from `parse_hwmon_filename()` and `hwmon_pmu__config_terms()` when tracing how user event syntax becomes PMU config.
