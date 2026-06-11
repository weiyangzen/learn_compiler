# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/cache.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/cache.json`
- Purpose: Zen 3 cache/IC/L2/L3 PMU catalog for core PMCs plus `L3PMC`; it defines request, hit/miss, prefetch, latency, instruction-cache, op-cache, and L3 lookup events.
- Important symbols/config: `l2_request_g1/g2`, `l2_cache_req_stat`, `l2_pf_*`, `ic_tag_hit_miss`, `op_cache_hit_miss`, `l3_*`, and `xi_*`; several entries use composite `UMask` values such as `0xf9`, `0xf6`, and `0xff`, and some switch unit to `L3PMC`.
- Dependencies/integration/risks: `amdzen3/recommended.json` builds most cache metrics from these names; latency counters document built-in divisors (`/4`, `/16`) and require companion fill/request counts, while “use X instead” descriptions show that some raw events are legacy or intentionally superseded.
