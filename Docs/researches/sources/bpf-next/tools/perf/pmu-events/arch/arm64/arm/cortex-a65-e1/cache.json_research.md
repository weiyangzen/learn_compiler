# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a65-e1/cache.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a65-e1/cache.json`
Extensive A65-E1 cache/TLB file: standard cache hierarchy aliases plus custom prefetch line-fill, write-stream mode, multi-level TLB walk/IPA cache, and unattributable coherency-request effects (`*_UNATT`). It is configuration-sensitive and detailed; study note: unattributable events indicate external requestors causing cache activity, which is valuable for system-level interference analysis.
