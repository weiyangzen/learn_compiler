# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/branch.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/branch.json`
AmpereOneX branch file extends the architectural branch aliases with many retired-branch breakdown events (`BR_SKIP_RETIRED`, `BR_IMMED_TAKEN_RETIRED`, prediction/misprediction subclasses, and `BRB_FILTRATE`). It materially improves branch attribution versus AmpereOne; study note: vendor branch-retire granularity here can support richer metrics even though none are defined in this file.
