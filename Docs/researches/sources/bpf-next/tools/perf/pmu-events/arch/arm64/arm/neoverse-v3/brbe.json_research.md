# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/brbe.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/brbe.json`
This tiny file declares the Branch Record Buffer Extension exposure for Neoverse V3. The only symbol is `BRB_FILTRATE`, which counts branch records surviving filtering and therefore depends on BRBE support and the common event-name registry for downstream lookup. Its integration value is enabling branch-record observability in perf; risk is low structurally, but study should note that “captured after filtering” is narrower than total branch execution and should not be compared directly to retired/speculative branch counters.
