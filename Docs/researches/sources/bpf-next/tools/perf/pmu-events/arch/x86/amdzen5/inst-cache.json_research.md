# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/inst-cache.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/inst-cache.json`
Purpose: Zen 5 instruction-cache and op-cache event definitions, plus fetch IBS tagging.

Important symbols/configuration: `ic_cache_fill_l2` and `ic_cache_fill_sys` distinguish L1I fill source broadly; `ic_fetch_ibs_events.*` exposes IBS fetch lifecycle; `ic_tag_hit_miss.*` counts instruction-cache access/hit/miss classes; `op_cache_hit_miss.*` does the same for the op cache.

Dependencies/integration: `recommended.json` uses `op_cache_hit_miss.op_cache_miss`, `op_cache_hit_miss.all_op_cache_accesses`, `ic_tag_hit_miss.instruction_cache_miss`, and `ic_tag_hit_miss.all_instruction_cache_accesses` for fetch miss ratios.

Risks: the instruction-cache miss ratio description explicitly notes misses hidden by op-cache hits, so the metric is front-end-path specific, not a universal fetch miss ratio. IBS tagged vs valid samples are also easy to confuse.

Study notes: the file provides both coarse fill-source counters and direct hit/miss ratios; the latter are the ones tied into recommended metrics.
