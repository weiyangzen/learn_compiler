# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/uncore-interconnect.json

Source group: `group-004489-9d1fc6c87bd1`
Grouped report: `Docs/researches/groups/group-004489-9d1fc6c87bd1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/uncore-interconnect.json`
Defines uncore arbitration/interconnect tracker occupancy and request-count events, all package-scoped and attached to `Unit: "ARB"`.

Important symbols are `UNC_ARB_TRK_OCCUPANCY.*`, `UNC_ARB_TRK_REQUESTS.*`, `UNC_ARB_COH_TRK_OCCUPANCY.All`, and `UNC_ARB_COH_TRK_REQUESTS.ALL`. The file distinguishes generic outgoing tracker traffic from coherency-tracker traffic, and uses `CounterMask` to turn occupancy into “cycles with at least one request”.

Dependencies are light but meaningful: [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json) uses `UNC_ARB_TRK_REQUESTS.ALL` and `UNC_ARB_COH_TRK_REQUESTS.ALL` to estimate system DRAM bandwidth use.

Risks are again normalization and scope. These are package-level request/allocation counters, so they cannot be interpreted like per-core bandwidth without topology-aware scaling. Study notes: this file is the interconnect-side complement to uncore-cache and offcore-request core events.
