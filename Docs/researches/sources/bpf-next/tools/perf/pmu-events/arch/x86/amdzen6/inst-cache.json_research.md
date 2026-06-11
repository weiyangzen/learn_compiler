# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/inst-cache.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/inst-cache.json`
Purpose: Zen 6 instruction-cache/op-cache/fetch-IBS definitions, with more explicit instruction-fill source locality than Zen 5.

Important symbols/configuration: IBS lifecycle is simplified to `tagged`, `filtered`, and `valid`. Op cache names compress to `op_cache_hit_miss.hit/miss/all`. New `ic_fills_from_sys.*` adds locality/source attribution paralleling data-cache fill vocab: `local_l2`, `local_ccx`, `near_cache`, `dram_io_near`, `far_cache`, `dram_io_far`, `alt_mem`, etc.

Dependencies/integration: provides the raw counters needed for I-cache locality metrics and retains op-cache hit/miss counters usable in fetch-ratio metrics.

Risks: the Zen 5 direct `ic_tag_hit_miss.*` family is absent, so any metric copied from Zen 5 must be rewritten. Source-locality categories imply broader semantic scope than simple L1I hit/miss.

Study notes: this file reveals a shift from pure hit/miss accounting toward source-aware instruction-fill analysis.
