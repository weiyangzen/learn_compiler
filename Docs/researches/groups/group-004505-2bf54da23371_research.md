## `sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/cache.json`
- Purpose: declarative PMU event catalog for Knights Landing cache, retired memory uops, and a very large `OFFCORE_RESPONSE` matrix focused on L2/tile hit locations and request classes.
- Important symbols/configuration: common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`; some entries add `PEBS`, `Data_LA`, `MSRIndex`, and `MSRValue`. Non-offcore events cover `CORE_REJECT_L2Q.*`, `FETCH_STALL.ICACHE_FILL_PENDING_CYCLES`, `L2_PREFETCHER.ALLOC_XQ`, `L2_REQUESTS.*`, `L2_REQUESTS_REJECT.ALL`, and `MEM_UOPS_RETIRED.*`.
- Dependencies: depends on a perf PMU-events reader that understands raw core events plus offcore programming through `MSRIndex` `0x1a6`/`0x1a7` and the encoded `MSRValue` filters.
- Integration role: this is the main Knights Landing source for cache-residency and request-routing aliases. The `OFFCORE_RESPONSE.*` families partition by requester (`ANY_CODE_RD`, `ANY_DATA_RD`, `ANY_READ`, `ANY_RFO`, `PF_*`, `BUS_LOCKS`, `PARTIAL_*`, `UC_CODE_READS`, etc.) and by response class such as `ANY_RESPONSE`, `L2_HIT_FAR_TILE`, `L2_HIT_NEAR_TILE`, `L2_HIT_THIS_TILE_{E,F,M,S}`, `L2_MISS`, and `OUTSTANDING`.
- Risks: the file is heavily repetitive and manually encoded, so copy/paste drift is the main maintenance hazard. Several descriptions impose programming constraints not expressed structurally, such as “valid only in SNC4 Cluster mode”, “program only on PMC0”, or “should be programmed on PMC1”. Precise retired-load events (`PEBS`/`Data_LA`) also carry implicit collection requirements.
- Study notes: `MEM_UOPS_RETIRED.*` is useful for retired-load/store mix, while `OFFCORE_RESPONSE.*` is the detailed routing/filter layer. `OUTSTANDING` entries are latency-weighted style counters, not simple request counts.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/counter.json`
- Purpose: declares per-unit counter inventory for Knights Landing PMUs.
- Important symbols/configuration: units listed are `core`, `CHA`, `EDC_ECLK`, `EDC_UCLK`, `iMC_DCLK`, `iMC_UCLK`, and `M2PCIe`. `core` has `3` fixed and `2` generic counters; all other listed units expose `4` generic and `0` fixed counters.
- Dependencies: consumed by tooling that needs PMU capacity metadata to validate event placement or present hardware capabilities.
- Integration role: this file is the sizing companion to the event JSON files; it tells the event consumer how many programmable/fixed slots exist per PMU block.
- Risks: field typing is inconsistent. Most counts are strings, but `iMC_UCLK.CountersNumGeneric` is a bare number `4`, which can break strict schema consumers.
- Study notes: only the `core` unit advertises fixed counters here, matching the fixed-counter references seen in `pipeline.json`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/floating-point.json`
- Purpose: defines a small floating-point/SIMD-focused subset of Knights Landing events.
- Important symbols/configuration: `MACHINE_CLEARS.FP_ASSIST` (`0xC3`/`0x4`) counts FP-assist clears; `UOPS_RETIRED.PACKED_SIMD` (`0xC2`/`0x40`) counts packed SIMD uops; `UOPS_RETIRED.SCALAR_SIMD` (`0xC2`/`0x20`) counts scalar SIMD uops. All target counters `0,1`.
- Dependencies: relies on the same core PMU event machinery as `pipeline.json`, especially `UOPS_RETIRED.*`.
- Integration role: offers higher-level SIMD mix indicators for perf users without requiring manual raw event programming.
- Risks: both SIMD events count micro-ops, not instructions, and the packed counter explicitly ignores vector width and mask activity. That makes them poor proxies for actual FLOP volume or 128/256/512-bit utilization.
- Study notes: `PACKED_SIMD` includes integer packed SIMD too, not just floating-point work. `FP_ASSIST` is more about exceptional/slow-path behavior than overall FP throughput.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/frontend.json`
- Purpose: captures front-end behavior around branch resteers, icache activity, and micro-sequencer entry.
- Important symbols/configuration: `BACLEARS.{ALL,COND,RETURN}` share `EventCode` `0xE6`; `ICACHE.{ACCESSES,HIT,MISSES}` share `EventCode` `0x80`; `MS_DECODED.MS_ENTRY` uses `0xE7/0x1`. All are on counters `0,1`.
- Dependencies: uses the generic core counters and pairs naturally with stall/cycle events from `pipeline.json`.
- Integration role: provides the front-end half of bottleneck analysis: branch recovery pressure, icache effectiveness, and decode fallback into MSROM.
- Risks: `ICACHE.MISSES` is event-count based, not stall-time based, so it should not be read as “cycles lost”. `BACLEARS` indicates resteers caused by front-end branch machinery, but not the downstream cost by itself.
- Study notes: `MS_DECODED.MS_ENTRY` is a good indicator that complex instructions are entering microcode flow; correlate it with `UOPS_RETIRED.MS` in `pipeline.json`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/memory.json`
- Purpose: defines memory-topology-oriented `OFFCORE_RESPONSE` aliases for Knights Landing, especially DDR vs MCDRAM and local vs far responses.
- Important symbols/configuration: nearly every entry is `EventCode` `0xB7`, `UMask` `0x1`, plus `MSRIndex`/`MSRValue`. Families include `ANY_CODE_RD`, `ANY_DATA_RD`, `ANY_PF_L2`, `ANY_READ`, `ANY_REQUEST`, `ANY_RFO`, `BUS_LOCKS`, `DEMAND_*`, `PARTIAL_*`, `PF_*`, and `UC_CODE_READS`. Response buckets include `DDR`, `DDR_FAR`, `DDR_NEAR`, `MCDRAM`, `MCDRAM_FAR`, `MCDRAM_NEAR`, and a few `NON_DRAM` cases. The file also adds `MACHINE_CLEARS.MEMORY_ORDERING`.
- Dependencies: depends on offcore-response MSR programming support and on the consumer honoring per-entry MSR restrictions such as `0x1a7`-only cases.
- Integration role: this is the memory-locality alias layer that complements `cache.json`. Where `cache.json` emphasizes tile/L2 source states, this file emphasizes whether responses came from DDR, MCDRAM, or non-DRAM space.
- Risks: the semantic buckets are not always pure. Several `*_MCDRAM_FAR` descriptions explicitly include “Other tile L2 hit far”, so names do not always map one-to-one to a physical memory device. Descriptions for some `PARTIAL_*` families also mention programming caveats that are not encoded as separate schema fields.
- Study notes: `DDR` vs `DDR_NEAR`/`DDR_FAR` and `MCDRAM` vs `MCDRAM_NEAR`/`MCDRAM_FAR` are the main locality splits. `NON_DRAM` appears only on selected families, so address-space coverage is not uniform across request types.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/pipeline.json`
- Purpose: broad core-pipeline event set for branches, clocks, retired instructions/uops, machine clears, allocation stalls, recycle queue behavior, and reservation-station pressure.
- Important symbols/configuration: `BR_INST_RETIRED.*` (`0xC4`) and `BR_MISP_RETIRED.*` (`0xC5`) are `PEBS=1`; clocks include programmable `CPU_CLK_UNHALTED.{REF,THREAD_P}` and fixed `CPU_CLK_UNHALTED.{REF_TSC,THREAD}`; instruction retirement includes fixed `INST_RETIRED.ANY`, programmable `ANY_P`, and precise `ANY_PS` (`PEBS=2`, counter `0` only). Stall families include `NO_ALLOC_CYCLES.*`, `RS_FULL_STALL.*`, and `RECYCLEQ.*`; `UOPS_RETIRED.{ALL,MS}` provides uop-level retirement counts.
- Dependencies: tied directly to the `core` PMU counter layout from `counter.json`, especially the fixed counters and PEBS-capable programmable slots.
- Integration role: this is the central execution/pipeline measurement set and the basis for IPC/CPI, branch accuracy, front-end delivery issues, and backend resource stalls.
- Risks: fixed-counter aliases and programmable aliases overlap semantically, so tooling must avoid double-measuring the same concept. Precise events have stronger placement/collection constraints than the JSON structure alone shows. Stall events such as `NO_ALLOC_CYCLES.*` and `RS_FULL_STALL.*` are attribution aids, not complete causal explanations.
- Study notes: `INST_RETIRED` plus `CPU_CLK_UNHALTED` yields classic IPC/CPI views; `UOPS_RETIRED.ALL` vs `INST_RETIRED.*` exposes instruction complexity; `RECYCLEQ.*` highlights memory-operation replay/recycle behavior rather than simple cache miss counts.
