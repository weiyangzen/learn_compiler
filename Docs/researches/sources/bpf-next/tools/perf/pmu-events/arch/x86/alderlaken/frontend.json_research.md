# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/frontend.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/frontend.json`
Captures a minimal frontend subset: branch address clears and instruction-cache access/miss counts. Important symbols are `BACLEARS.ANY`, `ICACHE.ACCESSES`, and `ICACHE.MISSES`, all exposed as raw counter encodings with descriptive text explaining cache-line granularity. These feed frontend-bound and branch-detection analysis in the metrics file, directly or conceptually alongside `TOPDOWN_FE_BOUND.*`. Risks: `ICACHE` counts “new cache line accesses” rather than every fetch, so naïve miss ratios can be misread without that semantics. Study notes: the PublicDescriptions are valuable because they explain why sequential accesses to the same line do not repeatedly increment.
