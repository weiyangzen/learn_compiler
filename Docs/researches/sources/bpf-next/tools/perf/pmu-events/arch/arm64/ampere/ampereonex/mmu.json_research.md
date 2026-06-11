# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/mmu.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/mmu.json`
Dedicated MMU event catalog for AmpereOneX covering OTB allocation, translation cache hits by stage/level, walk-cache lookup/refill, and walk faults/steps for data and instruction sides. It is richer than the older inline MMU subset in `core-imp-def`; the main schema risk is repeated misspelling of `PublicDescription` as `PublicDescrition`, which may drop metadata if parsers require exact keys.
