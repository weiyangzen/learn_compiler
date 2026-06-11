# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/cache.json

Source group: `group-004525-9f3e5907d646`
Grouped report: `Docs/researches/groups/group-004525-9f3e5907d646_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/cache.json`
- Purpose: large Skylake-X core/cache/offcore event catalog spanning L1D, L2, LLC, retired memory ops, prefetches, snoop responses, offcore queue occupancy, and MSR-programmed `OFFCORE_RESPONSE` filters.
- Important fields: core PMU encoding via `EventCode`/`UMask`; `PEBS` and `Data_LA` on retired memory events; `AnyThread` for shared-core accounting; `Errata` on `LONGEST_LAT_CACHE.*`; `Deprecated` on old aliases; `MSRIndex`/`MSRValue` for `OFFCORE_RESPONSE.*` filter programming.
- Key symbols/configuration: 
  - Cache hierarchy: `L1D_*`, `L2_LINES_*`, `L2_RQSTS.*`, `LONGEST_LAT_CACHE.*`.
  - Retired memory access sources: `MEM_INST_RETIRED.*`, `MEM_LOAD_RETIRED.*`, `MEM_LOAD_L3_HIT_RETIRED.*`, `MEM_LOAD_L3_MISS_RETIRED.*`.
  - Uncore queue pressure: `OFFCORE_REQUESTS.*`, `OFFCORE_REQUESTS_BUFFER.SQ_FULL`, `OFFCORE_REQUESTS_OUTSTANDING.*`.
  - Filtered responses: a very large `OFFCORE_RESPONSE.<request>.<location>.<snoop>` matrix encoded by MSR values.
- Dependencies: this file exports many names used by topdown-style metrics and any cache/memory analysis on Skylake-X. `counter.json` bounds how many of these can be collected concurrently on `core` and uncore units.
- Integration role: it is the main raw-data layer for SKX memory hierarchy analysis. The presence of detailed offcore response filters lets perf separate L3 hits, forwarded snoops, no-snoop-needed hits, remote DRAM, and related sources without hardcoding them elsewhere.
- Risks: several events overlap conceptually, so summing them can double-count. The `OFFCORE_RESPONSE` family is especially fragile because correct measurement depends on pairing the right event select with the correct MSR filter. `LONGEST_LAT_CACHE.*` carries visible errata `SKL057`, and `L2_LINES_OUT.USELESS_PREF` is explicitly deprecated.
- Study notes: treat the file as three layers: plain counts (`OFFCORE_REQUESTS.*`), occupancy sums / cycle-qualified occupancy (`OFFCORE_REQUESTS_OUTSTANDING.*`), and response classification (`OFFCORE_RESPONSE.*`). That separation is essential for deriving bandwidth, latency, and source attribution correctly.
