# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/floating-point.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/floating-point.json`
Defines Grand Ridge FP arithmetic counters: divider-active cycles, FP flops retired, width/precision-specific retired FP instructions, FP-assist clears, and FP divide uops. It feeds directly into the `Flops` metrics in `grr-metrics.json`; the main risk is mixing incompatible units in analysis, because some events count operations, others count instructions, and others count uops, with deprecated aliases (`SP`/`DP`) still present.
