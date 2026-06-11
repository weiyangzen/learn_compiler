# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/recommended.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/recommended.json`
- Purpose: curated Zen 4 metric pack combining cache/TLB/core/data-fabric/UMC counters into user-facing ratios, locality summaries, and bandwidth estimates.
- Important symbols/config: it mirrors Zen 3 cache/TLB metrics but expands heavily into DFPMC and UMCPMC aggregates such as `dram_*`, `*_dma_*`, `*_ccm*`, `local_socket_outbound_data_from_all_links`, and `umc_*` rates/bandwidths.
- Dependencies/integration/risks: this is the cross-file binding layer for `branch.json`, `cache.json`, `core.json`, `data-fabric.json`, `memory-controller.json`, `memory.json`, and `other.json`; there are visible duplicate metric definitions for `umc_cas_cmd_read_ratio` and `umc_cas_cmd_rate`, which is a concrete maintenance/schema risk.
