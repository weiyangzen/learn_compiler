# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/spe.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/spe.json`
Defines Statistical Profiling Extension population/feed/filter/collision events for T410 using architectural names only. The key symbols are the sample pipeline stages (`SAMPLE_POP`, `SAMPLE_FEED`, `SAMPLE_FILTRATE`, `SAMPLE_COLLISION`) and typed feed subsets for branches, loads, stores, generic operations, event filters, and latency filters. Dependency is the ARM SPE architectural event model rather than raw vendor encodings. Its integration role is enabling perf SPE users to inspect not only sampled operations but how many candidates were eligible, filtered, or collided. Main risk is misreading these as workload events instead of sampler-behavior counters. Study note: ratios like filtrate/feed or collision/population are usually more informative than raw counts.
