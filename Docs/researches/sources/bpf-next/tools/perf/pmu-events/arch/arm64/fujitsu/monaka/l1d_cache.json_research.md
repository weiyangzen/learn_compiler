# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/l1d_cache.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/l1d_cache.json`
A comprehensive Monaka L1D cache event file mixing architected aliases with raw demand subevents like `L1D_CACHE_DM*`, `L1D_CACHE_REFILL_DM*`, and `L1D_CACHE_BTC`. It underpins demand/prefetch/hit/refill/writeback studies and is a likely dependency for generic cache metrics exposed by `perf`. Risks are overlap and interpretation: some events are architected supersets, some are demand-only subsets, and `BTC` is a coherence/exclusive-upgrade signal rather than a simple miss/hit indicator.
