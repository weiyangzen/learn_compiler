# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cmn/sys/metric.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cmn/sys/metric.json`
Derived metrics over CMN uncore events: SLC miss rate, HN-F and MC retry rates, snoop-filter hit rate, and bandwidth formulas using flit counts and `duration_time`. Dependencies are the `arm_cmn` unit events from `cmn.json`; risk is that formulas assume fixed 32-byte flits and a matching CMN unit instance naming model.
