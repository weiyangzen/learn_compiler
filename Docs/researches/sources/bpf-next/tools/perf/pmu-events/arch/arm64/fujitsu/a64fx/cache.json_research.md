# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/cache.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/cache.json`
This is the A64FX cache/TLB catalog, mixing standard `ArchStdEvent` entries with many custom refill, miss-wait, swap, miss-count, and energy events. Important symbols include `L1D_CACHE_REFILL_PRF`, `L1D_CACHE_REFILL_DM`, `L2_MISS_WAIT`, `L2_MISS_COUNT`, `L2D_SWAP_DM`, `L2D_CACHE_SWAP_LOCAL`, and `EA_L2`; dependencies span the common architectural namespace plus A64FX-specific codes. It integrates as the core memory-hierarchy analysis layer, and the main risk is subtle cause taxonomy because refill events are split by demand/software-or-hardware-prefetch/hardware-prefetch and because “wait per cycle” events measure outstanding miss pressure rather than miss count.
