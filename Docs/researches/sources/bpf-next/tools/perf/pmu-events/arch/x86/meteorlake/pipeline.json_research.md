# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/pipeline.json

Source group: `group-004511-8a197fe4d08f`
Grouped report: `Docs/researches/groups/group-004511-8a197fe4d08f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/pipeline.json`
Purpose: large Meteor Lake core PMU event catalog for pipeline, branch, clocks, stalls, topdown, uops, vector, and assist metrics. It mixes `cpu_core` and `cpu_atom` entries in one table, so the same `EventName` often exists twice with different encodings and semantics.

Important symbols/configuration: common schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and `Unit`; some entries add `CounterMask`, `EdgeDetect`, `Invert`, `Errata`, `Deprecated`, or `MSRIndex`/`MSRValue`. Notable groups are retired/mispredicted branches (`BR_*`), clocks (`CPU_CLK_UNHALTED.*`), topdown slots (`TOPDOWN.*`, `TOPDOWN_*`), memory/load-stall proxies (`CYCLE_ACTIVITY.*`, `EXE_ACTIVITY.*`), LSD/RS/resource stalls, vector retire events, and uop issue/execute/retire events. Fixed counters are explicitly modeled for `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.*`, and `TOPDOWN.SLOTS`.

Dependencies/integration role: these entries depend on PMU unit selection via `Unit` and on hardware support for fixed counters, PEBS/retire-latency style precise events, and sometimes extra MSR programming. The file acts as the per-model vocabulary for perf-style event lookup and aliasing.

Risks: same event names span `cpu_core` and `cpu_atom` with different `EventCode`/`UMask`; consumers must disambiguate by `Unit`. Deprecated aliases (`BR_INST_RETIRED.IND_CALL`, `MACHINE_CLEARS.SLOW`) and errata-tagged events need filtering. Some descriptions mention PDIST, PEBS cost sampling, or sticky overflow behavior, so naive metric equivalence across units is unsafe.

Study notes: read this as a taxonomy rather than a flat list. First separate `cpu_core` from `cpu_atom`, then group by branches, clocks, topdown, memory stalls, and uops; the repeated naming patterns make the model much easier to navigate.
