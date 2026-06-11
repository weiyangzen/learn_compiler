# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/core-imp-def.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/core-imp-def.json`
Implementation-defined AmpereOneX PMU catalog, broadly similar to AmpereOne but with some text cleanup and extra events like `GPC_CPM_TRIGGER` and `MSC_ETM_COMMIT_STALL`. It is the vendor event backbone for topdown, stall, branch-flush, and execution-pipe metrics; risk remains high manual cross-reference cost, plus minor wording inconsistencies (`Preditable`, duplicated descriptions).
