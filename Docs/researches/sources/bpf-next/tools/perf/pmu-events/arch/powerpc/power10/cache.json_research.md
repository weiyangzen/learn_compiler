# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/cache.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/cache.json`
A very small POWER10 cache-oriented subset, mixing prefetch refill, L1I miss, prefetch reload, and concurrent instruction completion. Important symbols are `PM_LD_PREFETCH_CACHE_LINE_MISS`, `PM_L1_ICACHE_MISS`, `PM_L1_ICACHE_RELOADED_PREF`, and `PM_RUN_INST_CMPL_CONC`. Dependencies are POWER10 PMU encodings and surrounding PowerPC event catalogs. Integration role is likely as a category file for `perf list` organization rather than a full cache taxonomy. Risk is category ambiguity: `PM_RUN_INST_CMPL_CONC` is more execution-state than cache behavior, so consumers should not assume strict topical purity. Study note: POWER10 event files are split by topic, but some events naturally cross boundaries.
