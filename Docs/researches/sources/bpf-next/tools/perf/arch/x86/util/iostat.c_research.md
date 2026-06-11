# Research: sources/bpf-next/tools/perf/arch/x86/util/iostat.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/iostat.c`
- Purpose: implements perf `iostat` support for Intel uncore IIO PMUs by discovering root ports, building event groups, printing labels/prefixes, and converting counts into MB metrics.
- Important symbols/configuration: `iostat_metrics[]`, `struct iio_root_port`, root-port scan/filter helpers, `iostat_event_group()`, `iostat_prepare()`, `iostat_parse()`, and formatting/printing helpers.
- Dependencies/integration/risks: depends on sysfs layout under `bus/event_source/devices/uncore_iio_*`, regex-based filter parsing, and perf stat `evlist`/`evsel` storage via `evsel->priv`; watch ownership carefully because root-port objects move from global list state into event-private pointers, and `iostat_prepare()` recreates the evlist when existing `-e`/`-M` options are present.
