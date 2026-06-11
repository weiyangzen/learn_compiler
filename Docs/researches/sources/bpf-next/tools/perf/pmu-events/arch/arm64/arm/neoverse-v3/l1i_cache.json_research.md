# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/l1i_cache.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/l1i_cache.json`
This file defines Neoverse V3 L1 instruction-cache activity, including refills, demand/prefetch/hardware-prefetch accesses, hits, and line-fill-buffer hits. Key symbols include `L1I_CACHE_REFILL`, `L1I_CACHE_HIT_RD`, `L1I_CACHE_HIT_RD_FPRFM`, `L1I_LFB_HIT_RD`, and related prefetch-origin variants; it depends on the shared architectural naming and later metric expressions. Its integration role is frontend memory analysis, and the main risk is fine-grained hit attribution: “cache hit,” “hit on prefetched line,” and “LFB hit while refill is in progress” are distinct events and should not be collapsed without care.
