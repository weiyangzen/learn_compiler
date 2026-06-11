# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/uncore-ddrc.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/uncore-ddrc.json`
Defines Hip08 uncore DDR controller events with `ConfigCode` selectors and `Unit: hisi_sccl,ddrc`, covering total read/write operations and DDR command categories such as precharge, active, rank change, and read/write change. It integrates with uncore PMU device naming rather than core PMU aliases. Study note: these are command/operation counters, not bandwidth metrics by themselves.
