# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/cache.json

Source group: `group-004512-1ab143f3481b`
Grouped report: `Docs/researches/groups/group-004512-1ab143f3481b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/cache.json`
Defines Nehalem EX cache, offcore-cache-response, and memory-latency-related PMU events. It starts with L1D/L1I/L2 stateful MESI events, prefetch and writeback activity, then expands into a very large matrix of `OFFCORE_RESPONSE.*` filters plus latency-threshold PEBS events and retired load locality events.

Important symbols/configuration include MESI-sliced event families (`L1D_CACHE_LD.*`, `L1D_CACHE_ST.*`, `L2_DATA_RQSTS.*`, `L2_RQSTS.*`, `L2_WRITE.*`), latency events (`LONGEST_LAT_CACHE.*`, `MEM_INST_RETIRED.LATENCY_ABOVE_THRESHOLD_*`), and especially `OFFCORE_RESPONSE.*` entries that require both `MSRIndex` and `MSRValue`. `Counter` restrictions matter: many L1D events are limited to `0,1`, while offcore response events are pinned to counter `2`, and latency-threshold events are pinned to counter `3`.

Integration role: this is the main Nehalem EX cache/offcore catalog. It depends on the shared pmu-events JSON schema plus hardware-specific MSR programming conventions exposed directly in the file (`MSRIndex: 0x1A6` for offcore filters, `0x3F6` for latency thresholds).

Risks are high because of scale and encoding density. The `OFFCORE_RESPONSE.*` matrix is vulnerable to silent bitmask mistakes, and counter pinning means these events cannot be freely composed. There are also human-description imperfections (`hit an previously allocated LFB`). Study note: separate the file mentally into three layers: on-core cache events, PEBS retired/load-latency events, and MSR-filtered offcore response events.
