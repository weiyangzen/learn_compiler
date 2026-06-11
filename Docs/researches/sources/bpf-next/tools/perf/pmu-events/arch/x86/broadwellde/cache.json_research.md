# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/cache.json

Source group: `group-004467-c3a997a3cd64`
Grouped report: `Docs/researches/groups/group-004467-c3a997a3cd64_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/cache.json`
- Purpose: enumerates Broadwell-DE cache, LLC, fill-buffer, offcore-request, and cache-source events used for raw counting and PEBS-assisted memory-source attribution.
- Important fields: `EventName`, `EventCode`, `UMask`, `Counter`, optional `CounterMask`, `AnyThread`, `PEBS`, `Data_LA`, `Errata`, `PublicDescription`. These encode the hardware selector tuple perf must program.
- Key symbols/configuration: includes L1/L2 flow events (`L1D.REPLACEMENT`, `L1D_PEND_MISS.*`, `L2_RQSTS.*`, `L2_TRANS.*`), LLC events (`LONGEST_LAT_CACHE.*`), memory-source retirement events (`MEM_LOAD_UOPS_RETIRED.*`, `MEM_LOAD_UOPS_L3_HIT_RETIRED.*`, `MEM_LOAD_UOPS_L3_MISS_RETIRED.*`), and offcore queue pressure/latency events (`OFFCORE_REQUESTS*`, `OFFCORE_RESPONSE`, `SQ_MISC.SPLIT_LOCK`).
- Dependencies: these raw names are consumed directly by metrics in `bdwde-metrics.json`, especially memory-bound, data-sharing, DRAM-latency, split-load/store, and cache-fill-bandwidth formulas.
- Integration role: supplies the cache/memory substrate for perf’s event database, including PEBS-capable precise load-source events and special offcore programming hooks.
- Risks: several entries carry errata (`BDM100`, `BDE70`, `BDM76`, `BDM35`), `OFFCORE_RESPONSE` requires special MSR pairing, and `AnyThread`/`CounterMask` variants can change semantics significantly from the base event name.
