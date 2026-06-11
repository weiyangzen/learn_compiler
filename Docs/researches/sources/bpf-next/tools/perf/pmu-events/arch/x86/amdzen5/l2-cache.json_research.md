# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/l2-cache.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/l2-cache.json`
Purpose: Zen 5 L2 request, hit/miss, prefetch, and fill-source event catalog.

Important symbols/configuration: request generation is split across `l2_request_g1.*` and `l2_request_g2.*`; status/result lives under `l2_cache_req_stat.*`; prefetch outcomes are broken into `l2_pf_hit_l2.*`, `l2_pf_miss_l2_hit_l3.*`, and `l2_pf_miss_l2_l3.*`; source attribution is `l2_fill_rsp_src.*`. Names distinguish IC vs DC paths, demand vs prefetch, and local vs far memory/cache sources.

Dependencies/integration: `recommended.json` builds most L2 access/hit/miss PTI metrics directly from this file. Expressions combine base requests with prefetch result counters, so naming stability matters.

Risks: there is overlap between request-side and result-side families; summing across both can double-count if the distinction is missed. `all_dc`, `all_no_prefetch`, and `all` have different inclusion rules. Source counters include alternate memory, which changes locality assumptions.

Study notes: the most useful conceptual split is request origin (`l2_request_g1`) vs access outcome (`l2_cache_req_stat`) vs prefetch outcome vs fill source.
