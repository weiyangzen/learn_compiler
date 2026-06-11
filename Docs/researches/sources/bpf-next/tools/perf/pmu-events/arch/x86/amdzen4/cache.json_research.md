# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/cache.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/cache.json`
- Purpose: Zen 4 cache/locality catalog spanning MAB allocation, data-source attribution, L2/L3 request status, prefetcher subtypes, and IC/op-cache access behavior.
- Important symbols/config: `ls_*fills_from_sys.*`, `l2_request_g1.*`, `l2_cache_req_stat.*`, typed `l2_pf_hit_l2.*` and `l2_pf_miss_*.*`, `ic_tag_hit_miss.*`, `op_cache_hit_miss.*`, `l3_lookup_state.*`, and sampled-latency pairs on `L3PMC` with `EnAllCores`, `EnAllSlices`, `SliceId`, and `ThreadMask`.
- Dependencies/integration/risks: `recommended.json` derives most cache metrics from this file; there is a visible typo in `BriefDescript6ion` for `ls_inef_sw_pref.all`, and many “all” counters are composite aliases whose meaning comes entirely from the vendor mask definition.
