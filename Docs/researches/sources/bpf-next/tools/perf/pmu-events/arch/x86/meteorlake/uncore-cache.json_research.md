# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/uncore-cache.json

Source group: `group-004511-8a197fe4d08f`
Grouped report: `Docs/researches/groups/group-004511-8a197fe4d08f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/uncore-cache.json`
Purpose: tiny Meteor Lake uncore cache-box event table for `HAC_CBO` allocation tracking.

Important symbols/configuration: two events are exposed, `UNC_HAC_CBO_TOR_ALLOCATION.ALL` and `.DRD`, both with `PerPkg: "1"`, `Counter: "0,1"`, and `Unit: "HAC_CBO"`. `EventCode` is shared (`0x35`) and differentiated by `UMask`.

Dependencies/integration role: package-scoped uncore PMU events, not per-core events. They fit into cache/home-agent monitoring around TOR allocation pressure and read allocation traffic.

Risks: extremely narrow coverage; consumers may overgeneralize these as “cache activity” when they only describe TOR allocations. `PerPkg` means aggregation semantics differ from core PMUs.

Study notes: treat this as a specialized adjunct to the broader uncore interconnect/memory tables, not a general cache hierarchy description.
