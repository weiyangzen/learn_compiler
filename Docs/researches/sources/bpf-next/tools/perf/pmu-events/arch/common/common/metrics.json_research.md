# Research: sources/bpf-next/tools/perf/pmu-events/arch/common/common/metrics.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/common/common/metrics.json`
Defines portable default perf metrics built from hardware, software, and cache aliases. Important expressions cover utilization, context switches, migrations, page faults, IPC, stall-per-instruction, idle frontend/backend fractions, effective cycle frequency, branch rate/miss rate, and several default miss-rate metrics for L1D/LLC/L1I/TLB/prefetch. Dependencies are broad: legacy hardware names, cache-event aliases, software clock events, `duration_time`, and conditional helpers like `has_event(...)` and `#target_cpu`. Integration role is perf’s architecture-independent derived metric library. Risks are event availability and naming consistency across PMUs; formulas degrade gracefully in a few places via `has_event`, but many miss-rate expressions assume matching load and miss events exist. Study note: this is the main bridge from raw event namespaces to user-facing summary metrics.
