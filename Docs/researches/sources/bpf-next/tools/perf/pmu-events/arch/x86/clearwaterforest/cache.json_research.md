# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/clearwaterforest/cache.json

Source group: `group-004477-dfe50da62ef8`
Grouped report: `Docs/researches/groups/group-004477-dfe50da62ef8_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/clearwaterforest/cache.json`
- Purpose: Clearwater Forest core cache/memory-access event catalog, mixing LLC access/miss events, retired memory uops, PEBS load-latency threshold events, and offcore response request classes.
- Important symbols/config: generic counters are mostly `0..7`, but some latency events are restricted to `0,1`. `MEM_UOPS_RETIRED.LOAD_LATENCY_GT_*` entries all share `EventCode: 0xd0`, `UMask: 0x5`, and program `MSRIndex: 0x3F6` with threshold-specific `MSRValue`. `OCR.*` events additionally program offcore-response MSRs `0x1a6,0x1a7`.
- Dependencies/integration: depends on perf support for auxiliary MSR programming, PEBS-tagged load-latency measurement, and offcore response filtering. Public descriptions mention PDIST counter availability, which is an extra hardware constraint beyond the listed counter numbers.
- Integration role: defines the higher-value cache/memory events users expect for core-side memory analysis: LLC miss/reference rates, load/store retirement, latency-threshold histograms, and offcore demand request accounting.
- Risks: these entries are configuration-heavy; wrong MSR programming would silently change meaning. Counter availability is not uniform, so generic schedulers must respect the narrower PEBS/PDIST constraints. `MEM_UOPS_RETIRED.STORE_LATENCY` is described as equivalent to `ALL_STORES`, so the name suggests more precision than the visible semantics provide.
- Study notes: split the file into three mechanisms:
  - simple architectural cache events (`LONGEST_LAT_CACHE.*`);
  - PEBS-retired memory uops with programmable latency threshold;
  - offcore response request classifiers (`OCR.*`) that rely on extra MSR filters.
