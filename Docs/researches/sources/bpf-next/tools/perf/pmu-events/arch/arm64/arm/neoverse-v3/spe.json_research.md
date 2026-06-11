# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/spe.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/spe.json`
This file declares Statistical Profiling Extension sample pipeline counters for Neoverse V3. Important symbols are `SAMPLE_POP`, `SAMPLE_FEED`, `SAMPLE_FILTRATE`, `SAMPLE_COLLISION`, and sample-type refinements like `SAMPLE_FEED_BR` and `SAMPLE_FEED_LAT`; these depend on SPE sampling support rather than ordinary counting only. It integrates as profiling-sampler observability, and the main risk is interpreting them as workload behavior directly when they actually describe the sample selection/filtering process.
