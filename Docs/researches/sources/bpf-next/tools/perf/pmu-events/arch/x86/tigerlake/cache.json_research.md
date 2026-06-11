# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/cache.json

Source group: `group-004531-94cfb787ba54`
Grouped report: `Docs/researches/groups/group-004531-94cfb787ba54_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/cache.json`
- Purpose: Tiger Lake cache/offcore-memory event table covering L1D pending misses, L2 fill/evict/request behavior, retired load/store memory-source events, offcore request counting, and software prefetch activity.
- Important symbols/config: Key families are `L1D_PEND_MISS.*`, `L2_LINES_*`, `L2_RQSTS.*`, `MEM_LOAD_RETIRED.*`, `MEM_INST_RETIRED.*`, `OFFCORE_REQUESTS*`, and `OCR.*`. Offcore-response events require paired `EventCode` values plus `MSRIndex`/`MSRValue` filters; many retired-load events use `Data_LA: 1`.
- Dependencies/integration: Depends on core PMU generic counters, offcore-response MSR programming, and schema support for multi-code/multi-MSR filters. It is a central dependency for Topdown/latency metrics because it exposes both request counts and outstanding-cycle style denominators.
- Risks/study notes: Several events are aliases or occupancy-style counters whose meaning changes with `CounterMask`/`Invert`. `OCR.*` events are especially tooling-sensitive because wrong MSR programming yields silent miscounts. `OFFCORE_REQUESTS_OUTSTANDING.*` can be used for average-latency derivation, but only if paired with the corresponding request-count event.
