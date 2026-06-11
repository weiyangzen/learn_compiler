# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/cache.json

Source group: `group-004508-ee2e4bdab43b`
Grouped report: `Docs/researches/groups/group-004508-ee2e4bdab43b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/cache.json`
- Purpose: Meteorlake cache/memory/offcore PMU catalog spanning L1/L2/L3, retired memory ops, offcore requests, and OCR filters.
- Important symbols/config: major families are `L1D_PEND_MISS.*`, `L2_LINES_*`, `L2_REQUEST.*`/`L2_RQSTS.*` aliases, `LONGEST_LAT_CACHE.*`, `MEM_*RETIRED*`, `MEM_LOAD_*`, `MEM_UOPS_RETIRED.LOAD_LATENCY_GT_*`, `OCR.*`, `OFFCORE_REQUESTS*`, `OFFCORE_REQUESTS_OUTSTANDING.*`, `SQ_MISC.BUS_LOCK`, and `SW_PREFETCH_ACCESS.*`; many retired-load/store events carry `Data_LA: "1"`, and OCR events use `MSRIndex`/`MSRValue`.
- Dependencies/integration: mixes `cpu_core` and `cpu_atom` PMUs in one file; some events require PEBS or threshold MSR programming, especially the load-latency buckets.
- Risks: heavy aliasing and mixed-unit duplication can hide semantic differences; offcore/OCR events are unusable without their MSR filter programming; some metrics are limited to narrow counter subsets (`0..3` or `0..1`).
- Study notes: read by layer: L1 pending pressure, L2 request/fill/evict behavior, LLC/offcore sourcing, then retired-memory attribution. The PEBS-friendly `Data_LA` and latency-threshold events are the most ABI/tooling-sensitive entries here.
