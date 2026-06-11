# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/cache.json

Source group: `group-004492-c1d94bd4eda4`
Grouped report: `Docs/researches/groups/group-004492-c1d94bd4eda4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/cache.json`
- Purpose: Ice Lake core PMU event catalog for cache hierarchy behavior, memory instruction retirement, offcore requests, offcore response filtering, and software/hardware prefetch traffic.
- Important symbols/config: major families are `L1D_*`, `L2_*`, `LONGEST_LAT_CACHE.*`, `MEM_INST_RETIRED.*`, `MEM_LOAD_*`, `OCR.*`, `OFFCORE_REQUESTS*`, `SQ_MISC.*`, and `SW_PREFETCH_ACCESS.*`. Notable extra fields include `Data_LA`, `CounterMask`, `EdgeDetect`, `Deprecated`, and offcore-programming fields `MSRIndex`/`MSRValue`. `OCR.*` records use paired event codes `0xB7, 0xBB`.
- Dependencies/integration: depends on perf support for complex offcore-response events that require MSR programming in addition to ordinary event select/umask encoding. This file is clearly richer than a simple alias list because it embeds the filter MSR payload.
- Risks: this is a high-complexity table with many near-duplicate `OCR.*` entries; a wrong `MSRValue` would silently change semantics. Some events are marked deprecated (`L2_RQSTS.MISS`, `L2_RQSTS.REFERENCES`) and should not be preferred. Several definitions are occupancy-style counters where `CounterMask`/`EdgeDetect` changes meaning materially (`FB_FULL_PERIODS`, `PENDING_CYCLES`, `CYCLES_WITH_*`).
- Study notes: separate the file into four modes of use: cache-local (`L1D/L2`), retired-load/store source attribution (`MEM_*`), offcore issuance/outstanding (`OFFCORE_REQUESTS*`), and fully filtered response classification (`OCR.*`). The `OCR.*` block is the ABI-sensitive part because it couples JSON schema to MSR programming details.
