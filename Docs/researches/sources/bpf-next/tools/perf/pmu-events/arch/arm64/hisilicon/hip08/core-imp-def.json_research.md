# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/core-imp-def.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/core-imp-def.json`
HiSilicon Hip08’s implementation-defined file mixes extra architected aliases for cache/TLB read/write/refill/writeback/invalidate events with raw frontend, prefetch, and memory-stall counters such as `IQ_IS_EMPTY`, `IF_IS_STALL`, `FETCH_BUBBLE`, `PRF_REQ`, `HIT_ON_PRF`, `EXE_STALL_CYCLE`, `MEM_STALL_ANYLOAD`, `MEM_STALL_L1MISS`, and `MEM_STALL_L2MISS`. It is the event-definition substrate that sibling Hip08 metrics rely on. Risks are terse naming, vendor-specific semantics, and dependence on raw codes later referenced numerically in metrics.
