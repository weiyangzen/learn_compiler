# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/other.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/other.json`
Miscellaneous Goldmont Plus events for fetch stalls and hardware interrupts: `FETCH_STALL.ALL`, ITLB-pending fetch stalls, and `HW_INTERRUPTS.*`. These integrate with frontend and VM files for latency diagnosis; study note is that the fetch-stall events count stalled cycles, not misses, while interrupt-mask events are strongly workload/OS dependent.
