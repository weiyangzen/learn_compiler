# Research: sources/bpf-next/tools/perf/tests/hwmon_pmu.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/hwmon_pmu.c`
- Purpose: tests hwmon PMU discovery/parsing by synthesizing a sysfs-like hwmon tree and verifying both filename parsing and event parsing.
- Key symbols: `test_events[]` define expected hwmon names/aliases and packed `hwmon_pmu_event_key`; `test_pmu_get()` creates `/tmp/.../hwmon1234` with `name`, `temp*_label`, and `temp*_input` files, then calls `perf_pmus__add_test_hwmon_pmu`; `do_test()` parses either `temp1`/`temp2` or fully qualified `hwmon_a_test_hwmon_pmu/.../`.
- Dependencies/integration: exercises `parse_events`, hwmon PMU registration, config packing into `attr.config`, and standalone `parse_hwmon_filename()`.
- Risks/study notes: `test_pmu_get()` cleanup path calls `test_pmu_put(dir, hwm)` even when `hwm` is `NULL`, which is only safe if that helper tolerates null in the unseen implementation; the test also assumes temp-directory shell cleanup via `rm -fr`.
