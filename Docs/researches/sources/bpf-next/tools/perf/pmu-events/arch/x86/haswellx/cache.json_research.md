# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/cache.json

Source group: `group-004489-9d1fc6c87bd1`
Grouped report: `Docs/researches/groups/group-004489-9d1fc6c87bd1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/cache.json`
Provides Haswell-EP/EX (`haswellx`) cache/offcore/memory-source events. It extends beyond client Haswell with explicit LLC/offcore filters, outstanding-request occupancy, and detailed PEBS memory-source attribution.

Important symbols include `L1D_PEND_MISS.*`, `L2_RQSTS.*`, `L2_TRANS.*`, `LONGEST_LAT_CACHE.*`, `MEM_LOAD_UOPS_*`, `MEM_UOPS_RETIRED.*`, `OFFCORE_REQUESTS.*`, `OFFCORE_REQUESTS_OUTSTANDING.*`, `OFFCORE_RESPONSE.*`, and `SQ_MISC.SPLIT_LOCK`. The `OFFCORE_RESPONSE` block is especially configuration-heavy, using `EventCode 0xB7,0xBB` plus `MSRIndex/MSRValue` filters to encode precise request/response classes.

Dependencies are strong with [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json): many visible formulas reference these names even though the metrics live in the `haswell` directory. This shows the metric layer is shared across close model variants when event names align.

Risks are precision and errata. Many PEBS data-source events carry multiple errata tags and require careful interpretation; offcore outstanding counters also have known errata and specialized counter-mask semantics. Study notes: split the file into cache-fill/evict, request/reference, retired-memory-source, and offcore-filter sections.
