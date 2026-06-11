# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/l3-cache.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/l3-cache.json`
Purpose: Zen 6 L3 PMU definitions for lookup state and sampled latency by source, structurally very close to Zen 5.

Important symbols/configuration: `l3_lookup_state.*` and the paired `l3_xi_sampled_latency.*` / `l3_xi_sampled_latency_requests.*` families remain, still on `Unit: "L3PMC"` with `EnAllCores`, `EnAllSlices`, `SliceId`, and `ThreadMask`.

Dependencies/integration: intended to feed L3 access/miss/latency metrics exactly as in Zen 5, though the derived metric file is not included in this subset.

Risks: request counters are described as “Average sampled L3 requests”, which is wording that could confuse users expecting raw sampled counts; they are still the denominator counterpart for average-latency calculation. As with Zen 5, these are sampled source-specific latency aggregates, not universal load latency.

Study notes: semantically this is the least changed file across generations; portability is high here.
