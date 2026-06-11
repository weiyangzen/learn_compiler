# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/counter.json

Source group: `group-004497-e324b01994a1`
Grouped report: `Docs/researches/groups/group-004497-e324b01994a1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/counter.json`
- Purpose: compact counter-capacity description for Ivy Bridge PMU units.
- Important symbols/config: each object declares `Unit`, `CountersNumFixed`, and `CountersNumGeneric` for `core`, `ARB`, and `CBOX`.
- Dependencies: this file is infrastructural rather than analytical; other event tables implicitly rely on these capacities for scheduling/grouping feasibility.
- Integration role: lets tooling know how many programmable versus fixed counters exist per PMU domain, which matters for multiplexing, grouping, and validation.
- Risks: extremely small but important file; any wrong capacity here would skew counter-allocation behavior across many otherwise-correct event definitions.
- Study notes: treat it as platform metadata, not an event catalog. `core` has 3 fixed and 4 generic counters; `ARB` and `CBOX` are far more constrained.
