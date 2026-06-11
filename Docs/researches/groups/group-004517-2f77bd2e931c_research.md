## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/cache.json`
- Purpose: cache/coherency/offcore memory-source event catalog for Sapphire Rapids core PMU, spanning L1/L2/L3 activity, snoop responses, retired memory ops, and offcore response classification.
- Important symbols/config: common schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`; advanced qualifiers include `CounterMask`, `EdgeDetect`, `Deprecated`, `Data_LA`, and offcore filter programming via `MSRIndex`/`MSRValue`.
- Notable families: `CORE_SNOOP_RESPONSE.*` for coherence outcomes; `L1D_*`, `L2_*`, `LONGEST_LAT_CACHE.*`; retired memory-source events like `MEM_LOAD_RETIRED.*` / `MEM_LOAD_L3_*`; large `OCR.*` set encoding local/remote/L3/PMM/SNC response filters; `OFFCORE_REQUESTS*` and `SW_PREFETCH_ACCESS.*`.
- Dependencies/integration: several events are only meaningful with platform state or extra programming visible here, especially offcore events using `0x2A,0x2B` plus response-filter MSRs and precise load attribution via `Data_LA`; aliases (`L2_REQUEST.*` vs `L2_RQSTS.*`) and deprecated names must coexist for user-facing compatibility.
- Risks: mixed scopes are easy to misread, e.g. some snoop events count on all hyperthreads of a core, some counters are core-only vs `0..7`; SNC/PMM/CXL-sensitive events change meaning with hardware config; typo-heavy descriptions suggest these JSONs are documentation-grade metadata, not a normalized spec.
- Study notes: learn this file by grouping into coherence, cache fill/evict, retired load/store source attribution, and offcore-response filters; the `MSRValue` patterns are the critical ABI-like part because they encode request/response masks perf must program exactly.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/counter.json`
- Purpose: declares PMU counter inventory per unit on Sapphire Rapids.
- Important symbols/config: each object has `Unit`, `CountersNumFixed`, `CountersNumGeneric`; `core` exposes `4` fixed and `8` generic counters, while uncore units such as `PCU`, `IIO`, `CHA`, `UPI`, `CXLCM`, `UBOX`, `MDF` expose only generic counters with varying widths.
- Dependencies/integration: this is capacity metadata for event scheduling; other event JSON files depend on these limits when `perf` decides whether a set of events is simultaneously programmable.
- Risks: unit names are hardware-domain specific and heterogeneous; misreading core vs uncore capacities will lead to invalid multiplexing assumptions, especially with `CXLCM` having `8` generic counters while many others have `4` or fewer.
- Study notes: treat this as the resource map for the directory; it explains why many event files restrict `Counter` sets and why fixed-counter architectural events are special.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/floating-point.json`
- Purpose: floating-point execution/retirement event catalog, covering divider utilization, FP assists, port dispatch, flop-width buckets, and half-precision extensions.
- Important symbols/config: `ARITH.FPDIV_ACTIVE`, `ASSISTS.FP`, `ASSISTS.SSE_AVX_MIX`, `FP_ARITH_DISPATCHED.*`, `FP_ARITH_INST_RETIRED.*`, and `FP_ARITH_INST_RETIRED2.*`; several names are explicit aliases (`PORT_0`/`V0`, etc.).
- Dependencies/integration: retirement events encode semantic FLOP buckets via `UMask` and depend on MXCSR `DAZ`/`FTZ` settings per descriptions; all use programmable counters `0..7`, so they fit the core counter model from `counter.json`.
- Risks: the same instruction may count multiple operations, so these are not raw instruction counts; alias pairs can duplicate user-visible names; half-precision events in `...RETIRED2` are a separate family and easy to omit when studying AMX/AVX-512-era workloads.
- Study notes: split this file into utilization (`ARITH`, `DISPATCHED`), assist pathologies (`ASSISTS`), and arithmetic retirement buckets by scalar/vector and width; the width-specific retired events are the basis for FLOP-rate metrics.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/frontend.json`
- Purpose: front-end fetch/decode delivery event catalog for branch resteers, decode penalties, cache/TLB misses, DSB/MITE/MS path usage, and IDQ delivery gaps.
- Important symbols/config: `BACLEARS.ANY`, `DECODE.*`, `DSB2MITE_SWITCHES.*`, `FRONTEND_RETIRED.*`, `ICACHE_*`, `IDQ.*`, `IDQ_BUBBLES.*`, and `IDQ_UOPS_NOT_DELIVERED.*`; `FRONTEND_RETIRED.*` events rely on `MSRIndex 0x3F7` plus `MSRValue` filters.
- Dependencies/integration: this file mixes simple core events with filtered precise-distribution style retired events; latency-threshold variants (`LATENCY_GE_*`) form a frontend-stall ladder and likely feed top-down metrics/grouping from `metricgroups.json`.
- Risks: aliases between `IDQ_BUBBLES.*` and `IDQ_UOPS_NOT_DELIVERED.*` can double-count conceptually if both are used; `CounterMask`+`Invert` semantics are non-obvious and easy to misprogram; some events are about cycles, others retired instructions after a condition.
- Study notes: study in pipeline order: branch resteer -> decode source (DSB/MITE/MS) -> i-cache/iTLB misses -> delivery shortfall; the `FRONTEND_RETIRED` family is especially useful because it ties observed retirement to earlier front-end starvation.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/memory.json`
- Purpose: memory-latency/bandwidth/transactional-memory event catalog focused on demand-load stalls, latency-threshold sampling, DRAM source classification, and TSX/RTM memory aborts.
- Important symbols/config: `MEMORY_ACTIVITY.*`, `CYCLE_ACTIVITY.STALLS_L3_MISS`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `MEM_TRANS_RETIRED.STORE_SAMPLE`, many `OCR.*` DRAM/local/remote/SNC filters, `OFFCORE_REQUESTS.*`, `RTM_RETIRED.*`, and `TX_MEM.*`.
- Dependencies/integration: latency-threshold events use `Data_LA` plus `MSRIndex 0x3F6` with threshold `MSRValue`s, so they are sampling-oriented rather than plain counts; offcore memory-source events again depend on `0x2A,0x2B` and filter MSRs.
- Risks: several names overlap conceptually with `cache.json` offcore families, so file boundaries are topical rather than strict; threshold events count “randomly selected loads,” not all loads; SNC/local/remote distinctions are topology-dependent and can be misinterpreted on differently configured systems.
- Study notes: organize this file into stall cycles, sampled latency thresholds, memory-source attribution, and TSX/RTM diagnostics; the threshold ladder (`>4` to `>1024`) is the main progression to understand.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/metricgroups.json`
- Purpose: string-to-description map for metric group names, especially top-down microarchitecture analysis groupings.
- Important symbols/config: broad categories (`Frontend`, `Backend`, `Mem`, `Flops`, `CacheMisses`, etc.), level labels (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), and many specialized `tma_*_group` keys for issue-specific or category-specific rollups.
- Dependencies/integration: this file is naming metadata rather than event definitions; it likely groups formulas or metrics defined elsewhere, but only the group taxonomy is visible here.
- Risks: many near-duplicate labels exist (`MachineClears` vs `Machine_Clears`, `MemoryBW` vs `Memory_BW`, `TopdownL*` vs `tma_L*_group`), so downstream tooling must normalize carefully.
- Study notes: use this as the vocabulary index for perf metric presentation; it tells you which analysis lenses the Sapphire Rapids event set is intended to support even though formulas are not shown here.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/other.json`
- Purpose: small grab-bag of events not fitting the major category files, including page-fault assists, hardware interrupts, streaming-store response classification, and uncore request queue fullness.
- Important symbols/config: `ASSISTS.PAGE_FAULT`, `HW_INTERRUPTS.*`, `OCR.STREAMING_WR.ANY_RESPONSE`, `XQ.FULL_CYCLES`; the streaming-store OCR event uses offcore response MSR filters.
- Dependencies/integration: these events complement `pipeline.json` and `memory.json` by surfacing exceptional conditions and queue backpressure rather than steady-state throughput.
- Risks: category placement is loose; `OCR.STREAMING_WR.*` is related to the larger OCR families elsewhere, so users may miss it if they only inspect `memory.json`; `XQ.FULL_CYCLES` is cycle-based and easy to compare incorrectly with request-count events.
- Study notes: treat this file as “miscellaneous diagnostics”; it is small but useful for explaining pathological runs dominated by interrupts, page faults, or uncore saturation.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/pipeline.json`
- Purpose: broad execution-pipeline event catalog covering arithmetic unit busy time, assists, branch retire/mispredicts, clocks, cycle-activity, port utilization, instruction/uop flow, machine clears, load blocking, LSD, and top-down slot counters.
- Important symbols/config: architectural/fixed events like `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `TOPDOWN.SLOTS`; execution families `EXE_ACTIVITY.*`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, `UOPS_RETIRED.*`, `UOPS_DISPATCHED.PORT_*`; control-flow families `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`; recovery/clear families `INT_MISC.*`, `MACHINE_CLEARS.*`.
- Dependencies/integration: this is the backbone file for classic perf stat and top-down analysis; several events use fixed counters, some require `MSRIndex 0x3F7`, and some are explicitly deprecated aliases preserving compatibility (`ARITH.*DIVIDER_ACTIVE`, `RS_EMPTY.*`, `UOPS_*STALL_CYCLES`).
- Risks: many event names differ only by scope or encoding (`THREAD` vs `THREAD_P`, fixed vs programmable, per-thread vs per-core); top-down slot events on fixed counter 3 are central and easy to misuse if mixed with programmable equivalents; descriptions mix cycles, counts, slots, and sampled semantics.
- Study notes: learn this file as the “core PMU baseline”: clocks and retire first, then branches and clears, then execution/ports/uops, then top-down slots. The fixed-counter architectural events and `TOPDOWN.*` entries are the highest-priority anchors for understanding the rest.
