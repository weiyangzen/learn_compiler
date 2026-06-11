# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/pipeline.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/pipeline.json`
Defines Monaka pipeline occupancy and pipeline-adjacent stall signals: EAG/EX/FL/store-pipe valid counters, predicate-count counters, L1/L1I/L2 pipeline activity, gather/scatter flow counts, and architected `STALL_*` aliases for TLB/store/interlock subcauses. It is more elaborate than the A64FX file and exposes Monaka-specific execution/store structures like `STEA_VAL`, `STEB_VAL`, `STFL_VAL`, and `STPX_VAL`. Risks include non-obvious predicate normalization constants (32 or 64), event ordering differences vs A64FX, and mixed counting domains in one file.
