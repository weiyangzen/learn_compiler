# Research: sources/bpf-next/tools/perf/util/pmus.c

Source group: `group-004558-5dc18739747e`
Grouped report: `Docs/researches/groups/group-004558-5dc18739747e_research.md`

## `sources/bpf-next/tools/perf/util/pmus.c`
Global PMU registry and scanner built on two lists: `core_pmus` and `other_pmus`. Main responsibilities are lazy loading from `/sys/bus/event_source/devices`, sorting/deduplicating PMU names (`pmu_name_len_no_suffix`, `pmu_name_cmp`), finding PMUs by name/type/attr, iterating for event lookup, and formatting PMU-backed event listings. Dependencies include `pmu.c`, list sorting, tool/hwmon/drm PMU constructors, and printing callbacks. Integration-wise this file is the collection manager above individual `perf_pmu` objects and is what most higher-level code uses first. Visible risks/study points: global mutable state (`read_pmu_types`, static lists, cached core-PMU count) is not obviously synchronized except the extended-type probe, placeholder core PMU creation hides sysfs failures, and `perf_pmus__print_pmu_events` materializes/sorts all events eagerly.
