## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/cache.json`
- Purpose: large Skylake core-cache and offcore PMU event catalog. It covers L1D/L2/L3 activity, retired memory ops, outstanding requests, software prefetches, and the very large `OFFCORE_RESPONSE.*` namespace.
- Important symbols/configuration: common schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`; modifiers include `CounterMask`, `AnyThread`, `PEBS`, `Data_LA`, `Deprecated`, `Errata`, `MSRIndex`, and `MSRValue`. `OFFCORE_RESPONSE` entries are special because they use `EventCode: "0xB7, 0xBB"` plus dedicated MSR programming (`0x1a6,0x1a7`) to encode response filters.
- Dependencies: tightly coupled to Skylake generic counters `0,1,2,3`, to PEBS-capable sampling for `MEM_*_RETIRED` entries, and to offcore-response MSRs for the `OFFCORE_RESPONSE.*` families. It also overlaps semantically with `memory.json` for offcore/miss breakdowns.
- Integration role: this is the main source of cache/memory-hierarchy event names that higher-level metrics can compose into L1/L2/L3 miss, fill-buffer pressure, prefetch efficiency, and latency analyses. The naming patterns are systematic enough for tools to group by prefix such as `L2_RQSTS.*`, `MEM_LOAD_RETIRED.*`, or `OFFCORE_RESPONSE.DEMAND_DATA_RD.*`.
- Risks: many events are easy to misuse because of aliases/deprecation (`L2_LINES_OUT.USELESS_PREF`), errata (`LONGEST_LAT_CACHE.*` with `SKL057`), thread-scope modifiers (`AnyThread`), and threshold semantics via `CounterMask`. The offcore-response matrix is especially brittle because one wrong `MSRValue` changes the encoded response class entirely.
- Study notes: read this file by families, not linearly. The most important patterns are: `L1D_PEND_MISS` for outstanding FB pressure, `L2_RQSTS` for hit/miss/reference breakdowns, `MEM_INST_RETIRED` and `MEM_LOAD_RETIRED` for precise retired memory behavior, and `OFFCORE_RESPONSE` for combinatorial source/snoop/DRAM attribution.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/counter.json`
- Purpose: declares available counter resources for Skylake PMU units.
- Important symbols/configuration: `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. Visible units are `core` with `3` fixed and `4` generic counters, plus uncore-style units `CBOX`, `ARB`, and `cbox_0`.
- Dependencies: event files that name `Counter: "0,1,2,3"` implicitly depend on the `core` definition here. Any event targeting cbox/arb-style units depends on these resource counts matching the PMU unit selected elsewhere.
- Integration role: this file constrains scheduling/multiplexing of events. It explains why many events in adjacent files target only four generic counters and why fixed-counter architectural events are treated specially.
- Risks: mixed numeric/string encoding appears in the JSON (`"1"` vs `1`), which is harmless only if the consumer normalizes types. The presence of both `CBOX` and `cbox_0` suggests unit-name sensitivity matters.
- Study notes: use this file as the resource map before reasoning about event coexistence, especially when a metric needs multiple generic counters or fixed-counter assumptions.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/floating-point.json`
- Purpose: defines retired floating-point arithmetic and FP-assist events for Skylake.
- Important symbols/configuration: the core family is `FP_ARITH_INST_RETIRED.*` on `EventCode 0xC7`, split by scalar/vector width and element type (`SCALAR_*`, `128B_*`, `256B_*`, `VECTOR`, `4_FLOPS`). `FP_ASSIST.ANY` on `0xCA` captures assist cycles. Descriptions explicitly note DAZ/FTZ requirements in MXCSR.
- Dependencies: all events use generic counters `0,1,2,3`. Correct interpretation depends on SIMD width, instruction class, and MXCSR state, because some instructions count once and DPP/FMA-class instructions count twice.
- Integration role: these are the source events for FLOP-oriented metrics, FP scalar vs vector splits, and assist diagnostics. `metricgroups.json` names such as `Flops`, `FpScalar`, and `FpVector` likely group metrics built from this namespace.
- Risks: counts are not raw operation counts unless the consumer accounts for width and double-counting rules. `VECTOR` and `4_FLOPS` are aggregate-style selectors and can overlap conceptually with more specific subevents.
- Study notes: treat the descriptions as part of the ABI: they define what a “count” means for each width/type. For performance analysis, `FP_ASSIST.ANY` is the anomaly detector; the `FP_ARITH_INST_RETIRED.*` family is the volume classifier.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/frontend.json`
- Purpose: catalogs front-end fetch/decode/uop-delivery events, plus PEBS-based retired front-end latency/miss events.
- Important symbols/configuration: major families are `BACLEARS`, `DECODE/ILD_STALL`, `DSB2MITE_SWITCHES`, `FRONTEND_RETIRED.*`, `ICACHE_*`, `ICACHE_TAG.*`, `IDQ.*`, and `IDQ_UOPS_NOT_DELIVERED.*`. `FRONTEND_RETIRED.*` entries are notable for `MSRIndex 0x3F7`/`MSRValue` filters and PEBS use.
- Dependencies: depends on generic counters and on FE-specific MSR filtering for `FRONTEND_RETIRED.*`. Many events are aliases sharing identical encodings, such as `DECODE.LCP` and `ILD_STALL.LCP`, or `ICACHE_64B.IFTAG_STALL` and `ICACHE_TAG.STALLS`.
- Integration role: this file supplies the low-level event basis for front-end bandwidth vs latency analysis: DSB vs MITE sourcing, icache/ITLB misses, DSB miss penalties, and underdelivery into the RAT. It clearly aligns with top-down groups like `Frontend`, `FetchBW`, `FetchLat`, `DSB`, `DSBmiss`, and `IcMiss`.
- Risks: aliasing can cause duplicate-looking metrics if consumers do not deduplicate by encoding. `IDQ` events mix cycle counts, delivered-uop counts, thresholded cycle counts, and microcode interactions, so names alone are not enough to interpret them.
- Study notes: read in stages: fetch steering (`BACLEARS`, `ICACHE_*`), source selection (`DSB2MITE_SWITCHES`, `IDQ.DSB_*`, `IDQ.MITE_*`, `IDQ.MS_*`), then retirement-attributed stall attribution (`FRONTEND_RETIRED.LATENCY_GE_*` and miss filters).

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/memory.json`
- Purpose: specialized memory/transactional-memory catalog focused on latency thresholds, offcore L3/DRAM response filters, and TSX/HLE/RTM behavior.
- Important symbols/configuration: includes `CYCLE_ACTIVITY.*`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` with `MSRIndex 0x3F6` threshold values, `OFFCORE_REQUESTS*`/`OFFCORE_RESPONSE.*` miss-source refinements, `HLE_RETIRED.*`, `RTM_RETIRED.*`, `TX_EXEC.*`, and `TX_MEM.*`.
- Dependencies: relies on generic counters, PEBS/Data_LA for latency-threshold load sampling, and the same offcore-response MSR machinery seen in `cache.json`. TSX-related events depend on hardware transactional memory support being present and enabled.
- Integration role: augments the broader cache catalog with memory-latency and memory-source detail, especially L3-miss and local-DRAM/non-DRAM breakdowns. It is also the repository’s visible TSX abort/commit observability source.
- Risks: overlap with `cache.json` is substantial for offcore-response namespaces, so consumers must know which file contributes which subset. Latency-threshold events are sampled/thresholded rather than exact histograms, and TSX event names distinguish cause buckets that may still be non-exclusive at the user-analysis level.
- Study notes: separate this file into two conceptual halves: memory-latency attribution (`MEM_TRANS_RETIRED`, `OFFCORE_RESPONSE.*L3_MISS*`) and transactional-memory diagnostics (`HLE_*`, `RTM_*`, `TX_*`). The former is about source attribution; the latter is about abort taxonomy.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/metricgroups.json`
- Purpose: string map of metric-group names to human-readable descriptions, mostly for top-down microarchitecture analysis organization.
- Important symbols/configuration: keys include broad categories (`Backend`, `Frontend`, `Mem`, `Compute`), issue-oriented tags (`tma_issue*`), and hierarchy levels (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`). Values are short provenance/meaning strings rather than formulas.
- Dependencies: this file does not define metrics directly; it depends on metric definitions elsewhere using these group labels consistently.
- Integration role: acts as taxonomy metadata. It gives the grouping vocabulary that can be attached to event-derived metrics for UI, reporting, or filtering.
- Risks: several names are near-duplicates or legacy aliases (`MachineClears` vs `Machine_Clears`, `MemoryBW` vs `Memory_BW`, `TopdownL*` vs `tma_L*_group`). Consumers need normalization rules if they want stable grouping.
- Study notes: this file is best read as a controlled vocabulary, not executable configuration. The dense `tma_*` namespace shows strong alignment with top-down analysis layers and issue drilldowns.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/other.json`
- Purpose: small miscellaneous event file for events that do not fit the larger thematic files.
- Important symbols/configuration: only two events are present: `HW_INTERRUPTS.RECEIVED` (`0xCB`) and `MEMORY_DISAMBIGUATION.HISTORY_RESET` (`0x09`), both on generic counters.
- Dependencies: depends only on the generic core counters declared in `counter.json`.
- Integration role: fills gaps in the event catalog with low-volume but still potentially useful observability points: external interrupt rate and memory-disambiguation predictor resets.
- Risks: very sparse file, so consumers may overlook it entirely. `MEMORY_DISAMBIGUATION.HISTORY_RESET` has no public description here, making interpretation more fragile than the better-documented files.
- Study notes: these are specialist diagnostics, not foundation metrics. Keep them in mind for anomaly investigation rather than routine top-down analysis.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/pipeline.json`
- Purpose: broad execution-pipeline catalog spanning branches, clocks, cycle-activity stalls, decoder/LSD behavior, machine clears, resource stalls, uop issue/execute/retire, and port utilization.
- Important symbols/configuration: major families include `ARITH.DIVIDER_ACTIVE`, `BR_INST_RETIRED.*`, `BR_MISP_*`, `CPU_CLK_*`, `CYCLE_ACTIVITY.*`, `EXE_ACTIVITY.*`, `ILD_STALL.LCP`, `INST_*`, `INT_MISC.*`, `LD_BLOCKS*`, `LSD.*`, `MACHINE_CLEARS.*`, `OTHER_ASSISTS.ANY`, `RESOURCE_STALLS.*`, `RS_EVENTS.*`, `UOPS_DISPATCHED_PORT.*`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, and `UOPS_RETIRED.*`.
- Dependencies: mixes fixed counters (`INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `CPU_CLK_UNHALTED.REF_TSC`) with generic counters. Some branch and retire events carry errata (`SKL091`, `SKL044`), and PEBS variants exist for retired branches and instructions.
- Integration role: this is the core execution-side event inventory. It provides the building blocks for CPI-style analysis, top-down retiring/bad-speculation/backend-bound breakdowns, branch quality, port pressure, and front-end/back-end handoff behavior.
- Risks: there are many aliases and near-aliases (`BR_INST_RETIRED.COND` vs `.CONDITIONAL`, multiple clock-event spellings, `LSD.CYCLES_4_UOPS` vs `.CYCLES_OK`). Counter semantics differ sharply between raw counts, per-cycle occupancy, thresholded cycles via `CounterMask`, and inverted conditions, so direct comparison across names is easy to botch.
- Study notes: organize by pipeline stage: clocks/instructions, speculation/clears, load/store blocking, front-end loop/decode side, execution-port utilization, then uop lifecycle (`ISSUED` -> `EXECUTED` -> `RETIRED`). This file is the best visible foundation for understanding Skylake top-down metric construction.
