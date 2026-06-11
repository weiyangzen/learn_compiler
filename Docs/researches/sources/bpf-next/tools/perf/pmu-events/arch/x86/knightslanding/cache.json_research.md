# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/cache.json

Source group: `group-004505-2bf54da23371`
Grouped report: `Docs/researches/groups/group-004505-2bf54da23371_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/cache.json`
- Purpose: declarative PMU event catalog for Knights Landing cache, retired memory uops, and a very large `OFFCORE_RESPONSE` matrix focused on L2/tile hit locations and request classes.
- Important symbols/configuration: common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`; some entries add `PEBS`, `Data_LA`, `MSRIndex`, and `MSRValue`. Non-offcore events cover `CORE_REJECT_L2Q.*`, `FETCH_STALL.ICACHE_FILL_PENDING_CYCLES`, `L2_PREFETCHER.ALLOC_XQ`, `L2_REQUESTS.*`, `L2_REQUESTS_REJECT.ALL`, and `MEM_UOPS_RETIRED.*`.
- Dependencies: depends on a perf PMU-events reader that understands raw core events plus offcore programming through `MSRIndex` `0x1a6`/`0x1a7` and the encoded `MSRValue` filters.
- Integration role: this is the main Knights Landing source for cache-residency and request-routing aliases. The `OFFCORE_RESPONSE.*` families partition by requester (`ANY_CODE_RD`, `ANY_DATA_RD`, `ANY_READ`, `ANY_RFO`, `PF_*`, `BUS_LOCKS`, `PARTIAL_*`, `UC_CODE_READS`, etc.) and by response class such as `ANY_RESPONSE`, `L2_HIT_FAR_TILE`, `L2_HIT_NEAR_TILE`, `L2_HIT_THIS_TILE_{E,F,M,S}`, `L2_MISS`, and `OUTSTANDING`.
- Risks: the file is heavily repetitive and manually encoded, so copy/paste drift is the main maintenance hazard. Several descriptions impose programming constraints not expressed structurally, such as “valid only in SNC4 Cluster mode”, “program only on PMC0”, or “should be programmed on PMC1”. Precise retired-load events (`PEBS`/`Data_LA`) also carry implicit collection requirements.
- Study notes: `MEM_UOPS_RETIRED.*` is useful for retired-load/store mix, while `OFFCORE_RESPONSE.*` is the detailed routing/filter layer. `OUTSTANDING` entries are latency-weighted style counters, not simple request counts.
