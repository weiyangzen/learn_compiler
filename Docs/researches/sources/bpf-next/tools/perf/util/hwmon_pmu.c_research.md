# Research: sources/bpf-next/tools/perf/util/hwmon_pmu.c

Source group: `group-004553-68870d054020`
Grouped report: `Docs/researches/groups/group-004553-68870d054020_research.md`

## `sources/bpf-next/tools/perf/util/hwmon_pmu.c`
- Purpose: implements hwmon sensors as perf PMUs backed by sysfs files rather than `perf_event_open`. It discovers `/sys/class/hwmon/*`, exposes sensor events/aliases, parses event terms, opens sensor input files, and reads counts.
- Important symbols/config: `struct hwmon_pmu` extends `perf_pmu` with an event hashmap; `parse_hwmon_filename()` parses `<type><num>_<item>` names; `hwmon_pmu__read_events()` scans and caches available files/labels; `hwmon_pmu__for_each_event()` synthesizes PMU event descriptions; `evsel__hwmon_pmu_open/read()` implement runtime collection.
- Dependencies/integration: depends on perf PMU/event parsing infrastructure, `hashmap`, thread/cpu map abstractions, and sysfs directory/file APIs. `attr.config` stores a packed `union hwmon_pmu_event_key`.
- Risks/study notes: behavior relies on sorted `hwmon_type_strs`/`hwmon_item_strs` for `bsearch()`. Discovery is cached via `pmu.sysfs_aliases_loaded`, so runtime sensor-file changes are not refreshed automatically. Reads duplicate the same sysfs input file per CPU/thread slot, which matches perf’s matrix model but is not a hardware counter in the normal sense.
