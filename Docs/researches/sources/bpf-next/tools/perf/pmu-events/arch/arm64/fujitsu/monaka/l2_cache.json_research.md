# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/l2_cache.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/l2_cache.json`
Covers Monaka unified L2 cache and L2 instruction-TLB events, combining standard ARM aliases with raw demand/refill/writeback subevents such as `L2D_CACHE_DM*`, `L2D_CACHE_REFILL_DM_WR_EXCL`, `L2D_CACHE_WB_*`, `L2D_CACHE_FB`, and `L2D_CACHE_BTC`. It integrates L1 miss behavior with outer-cache and coherence analysis. Risks: cache and TLB topics share one file, and several architected aliases are broader than the raw demand-only counters, so derived ratios must choose the right scope.
