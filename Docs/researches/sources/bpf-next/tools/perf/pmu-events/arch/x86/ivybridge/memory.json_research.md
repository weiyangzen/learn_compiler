# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/memory.json

Source group: `group-004497-e324b01994a1`
Grouped report: `Docs/researches/groups/group-004497-e324b01994a1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/memory.json`
- Purpose: Ivy Bridge memory-pathology and precise-memory-transaction catalog, especially load-latency thresholding, misalignment, page-walk LLC misses, and DRAM-return offcore filters.
- Important symbols/config: `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` events all reuse `EventCode: 0xCD` with `MSRIndex: 0x3F6` and varying `MSRValue`, and they are restricted to `Counter: "3"` with `PEBS: "2"`. The `OFFCORE_RESPONSE.*.LLC_MISS.DRAM` events use MSR-programmed filters like the cache file.
- Dependencies: depends on PEBS-capable precise sampling and model-specific MSR threshold/filter programming. It complements `cache.json` by specializing the DRAM-return and latency-threshold cases.
- Integration role: supplies the raw events needed for precise long-latency load sampling and some memory-bound drilldowns.
- Risks: PMC3-only constraints are easy to violate if tooling ignores `Counter: "3"`. Threshold families are semantically similar but operationally exclusive because they share one threshold MSR; selecting multiple different thresholds simultaneously would require careful handling.
- Study notes: there are two major subdomains here: precise latency-threshold sampling and offcore-response DRAM filters. The latency threshold series is especially useful for binary-search style profiling of load-latency distributions.
