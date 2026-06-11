# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/cache.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/cache.json`
Architectural cache/TLB event registry plus a few errata annotations, covering L1/L2 cache access/refill/writeback, TLB refill/access, walk counts, and local miss events like `L1D_CACHE_LMISS_RD`. Integration is direct into perf JSON ingestion and later metric expressions; main risk is `L1D_CACHE_INVAL` being explicitly tagged with `Errata AC03_CPU_41`, so downstream consumers should not treat it as unqualified truth.
