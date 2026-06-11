# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/l3-cache.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/l3-cache.json`
Purpose: Zen 5 L3 PMU definitions for lookup hit/miss and sampled miss-latency by source locality.

Important symbols/configuration: all entries use `Unit: "L3PMC"`. `l3_lookup_state.*` provides direct L3 access/hit/miss counts. `l3_xi_sampled_latency.*` and `l3_xi_sampled_latency_requests.*` pair summed sampled latency with sampled request counts for DRAM near/far, near/far cache, and extension memory near/far. Latency events also carry `EnAllCores`, `EnAllSlices`, `SliceId`, and `ThreadMask`.

Dependencies/integration: `recommended.json` divides `l3_xi_sampled_latency.*` by `l3_xi_sampled_latency_requests.*` to compute average read-miss latency, and uses `l3_lookup_state.*` for access/miss totals.

Risks: latency counters are sampled aggregates, not raw cycle sums for all misses. The extra slice/core/thread config fields are part of the ABI for correct programming; omitting them would change semantics.

Study notes: always pair `*_latency` with the matching `*_requests`; neither is meaningful alone for averages.
