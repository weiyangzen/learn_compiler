# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/metrics.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/metrics.json`
Defines a sizeable derived-metric layer for Hip08: Topdown L1/L2/L3, branch and flush decomposition, core vs memory bound, cache/TLB miss metrics, and raw-event-based formulas using explicit selectors like `armv8_pmuv3_0@event\=0x201d@`. It depends on both named architected events and sibling raw-code events from Hip08 definition files, so it is the highest-level analysis surface here. Risks are strong coupling to exact event availability, potential divide-by-zero cases, and reduced readability because some dependencies are only visible as literal event codes.
