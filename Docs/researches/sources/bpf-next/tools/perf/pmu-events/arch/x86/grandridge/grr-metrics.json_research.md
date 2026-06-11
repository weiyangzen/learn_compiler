# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/grr-metrics.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/grr-metrics.json`
This is the derived-metric layer for Grand Ridge: power residency, CPI/IPC/frequency, TLB/cache miss-per-instruction ratios, IO and memory bandwidth, SMI, and extensive topdown/TMA formulas. It depends on many events from the other Grand Ridge JSONs plus uncore/MSR pseudo-sources like `msr@tsc@`, `duration_time`, `#SYSTEM_TSC_FREQ`, and several event names not visible in this subset, so the main risk is broken formulas if referenced symbols or aliases drift; also note the fixed `6 * CPU_CLK_UNHALTED.CORE` denominator baked into many topdown metrics.
