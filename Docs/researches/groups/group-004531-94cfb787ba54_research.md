## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-memory.json`
- Purpose: Snow Ridge X uncore integrated-memory-controller event table; models DRAM traffic, command issuance, queueing, throttling, refresh/power states, and free-running clock sources.
- Important symbols/config: `Unit` splits normal channel PMU use (`iMC`) from freerun (`imc_free_running`); `PerPkg: 1` marks package-scoped accounting; common encodings are `UNC_M_CAS_COUNT.*`, `UNC_M_PRE_COUNT.*`, `UNC_M_RPQ_*`, `UNC_M_WPQ_*`, power/throttle events, and derived aliases `LLC_MISSES.MEM_READ` / `.MEM_WRITE` with `ScaleUnit: 64Bytes`. `MetricExpr` appears on power percentage-style metrics.
- Dependencies/integration: Depends on the perf PMU-events JSON schema fields (`EventCode`, `UMask`, `Counter`, `MetricExpr`, `Experimental`) and on matching hardware units/counters exposed for Snow Ridge iMC channels; queue families are internally paired (`INSERTS`, `CYCLES_NE`, `OCCUPANCY`) for average-latency/occupancy derivation.
- Risks/study notes: Many entries are `Experimental`; several descriptions note non-additive behavior when multiple ranks are selected, so naive aggregation can be wrong. Page-policy interpretation matters (`RD_REG`, `RD_PRE_*`, underfill variants). Good file to study for uncore naming conventions, channel/package scoping, and how perf encodes derived bandwidth-like aliases from raw CAS counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-power.json`
- Purpose: Snow Ridge X PCU/uncore power-management event table, focused on package C-state residency, phase shedding, frequency clipping/limits, PROCHOT, transition time, and occupancy of core power states.
- Important symbols/config: All events use `Unit: PCU` and `PerPkg: 1`; key families are `UNC_P_PKG_RESIDENCY_*`, `UNC_P_FREQ_*`, `UNC_P_FIVR_PS_*`, `UNC_P_POWER_STATE_OCCUPANCY.*`, and thermal/power throttling indicators like `UNC_P_PROCHOT_*` and `UNC_P_PMAX_THROTTLED_CYCLES`.
- Dependencies/integration: Same PMU-events schema dependency as the other JSON files; this file complements `uncore-memory.json` by exposing package-level causes for throttling or latency shifts that can explain memory-controller behavior.
- Risks/study notes: Most entries are `Experimental`; descriptions distinguish “upper limit” vs “lower limit” constraints, which matters for interpretation. Occupancy and residency counters are not the same as transition counters, so combining them without understanding exclusion/overlap can mislead.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/virtual-memory.json`
- Purpose: Snow Ridge X core virtual-memory/TLB event table for DTLB/ITLB misses, STLB hits, page-walk completion/pending, EPT activity, and retired memory ops with TLB misses.
- Important symbols/config: Major families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `EPT.*`, `LD_BLOCKS.DTLB_MISS`, and `MEM_UOPS_RETIRED.DTLB_MISS*`. Page-size-specific split uses distinct `UMask` values for `4K`, `2M_4M`, and `1G`. Some retired-memory entries set `PEBS: 1` and `Data_LA: 1`.
- Dependencies/integration: Depends on precise-event support and data-address sampling metadata for PEBS-capable events; integrates with frontend/cache analysis because ITLB and DTLB misses can explain fetch or retired-memory stalls measured elsewhere.
- Risks/study notes: `WALK_PENDING` counters are occupancy-style per-cycle counts, not walk counts. `SampleAfterValue` differs widely, suggesting different profiling cost/rarity expectations. EPT entries are virtualization-specific; consumers must not treat them as generic host-only TLB activity.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/cache.json`
- Purpose: Tiger Lake cache/offcore-memory event table covering L1D pending misses, L2 fill/evict/request behavior, retired load/store memory-source events, offcore request counting, and software prefetch activity.
- Important symbols/config: Key families are `L1D_PEND_MISS.*`, `L2_LINES_*`, `L2_RQSTS.*`, `MEM_LOAD_RETIRED.*`, `MEM_INST_RETIRED.*`, `OFFCORE_REQUESTS*`, and `OCR.*`. Offcore-response events require paired `EventCode` values plus `MSRIndex`/`MSRValue` filters; many retired-load events use `Data_LA: 1`.
- Dependencies/integration: Depends on core PMU generic counters, offcore-response MSR programming, and schema support for multi-code/multi-MSR filters. It is a central dependency for Topdown/latency metrics because it exposes both request counts and outstanding-cycle style denominators.
- Risks/study notes: Several events are aliases or occupancy-style counters whose meaning changes with `CounterMask`/`Invert`. `OCR.*` events are especially tooling-sensitive because wrong MSR programming yields silent miscounts. `OFFCORE_REQUESTS_OUTSTANDING.*` can be used for average-latency derivation, but only if paired with the corresponding request-count event.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/counter.json`
- Purpose: Declares Tiger Lake counter inventory per PMU unit rather than performance events.
- Important symbols/config: `core` exposes `CountersNumFixed: 4` and `CountersNumGeneric: 8`; `ARB` exposes two generic counters; `CLOCK` exposes one fixed counter and no generic counters.
- Dependencies/integration: This file is schema/config input for event scheduling and feasibility checks; it constrains how many simultaneous events the perf tooling can place on each PMU unit.
- Risks/study notes: Numeric fields mix quoted strings and one bare integer (`CLOCK` fixed counter), so consumers must tolerate inconsistent JSON typing. This file is small but ABI-relevant because wrong counter inventory breaks scheduling assumptions for all Tiger Lake event tables.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/floating-point.json`
- Purpose: Tiger Lake floating-point arithmetic and FP-assist event table, mostly for retired scalar/vector FLOP classification by width and precision.
- Important symbols/config: Main families are `ASSISTS.FP` and `FP_ARITH_INST_RETIRED.*`; widths are split into scalar, `128B`, `256B`, `512B`, plus grouped aliases like `4_FLOPS`, `8_FLOPS`, and `VECTOR`. Most events can run on all eight generic counters.
- Dependencies/integration: Depends on perf JSON schema and on hardware interpretation of `UMask` subsets of `0xc7`; integrates with metric groups such as `Flops`, `FpScalar`, and `FpVector` named in `metricgroups.json`.
- Risks/study notes: Descriptions explicitly warn that some instructions count twice and that DAZ/FTZ in `MXCSR` must be set for intended semantics. These are not raw FLOP totals unless the consumer understands per-event operation multiplicity.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/frontend.json`
- Purpose: Tiger Lake frontend/fetch/decode event table for resteers, DSB/MITE/MS path selection, frontend-retired stall attribution, i-cache/iTLB misses, and IDQ delivery shortfall.
- Important symbols/config: Important families are `BACLEARS.ANY`, `DSB2MITE_SWITCHES.*`, `FRONTEND_RETIRED.*`, `ICACHE_*`, `IDQ.*`, and `IDQ_UOPS_NOT_DELIVERED.*`. `FRONTEND_RETIRED.*` entries are configured through `MSRIndex: 0x3F7` plus event-specific `MSRValue`, showing a filtered precise-event design.
- Dependencies/integration: Depends on programmable MSR filters, core PMU counters, and the broader topdown model; pairs naturally with `pipeline.json` recovery/slots events and `virtual-memory.json` ITLB/STLB miss events.
- Risks/study notes: Many counters are thresholded variants of the same base event, so naming differences reflect filter programming more than distinct hardware blocks. Aliases (`DECODE.LCP` vs `ILD_STALL.LCP`, `ICACHE_*` alias pairs) can produce duplicate semantics if both are surfaced.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/memory.json`
- Purpose: Tiger Lake memory-latency and transactional-memory table, with coarse cycle-activity stall counters, sampled load-latency thresholds, offcore L3-miss demand reads, and TSX/RTM abort taxonomy.
- Important symbols/config: Major groups are `CYCLE_ACTIVITY.STALLS_L3_MISS`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` using `MSRIndex: 0x3F6` threshold programming, `OFFCORE_REQUESTS.L3_MISS_DEMAND_DATA_RD`, `RTM_RETIRED.*`, `TX_EXEC.*`, and `TX_MEM.*`.
- Dependencies/integration: Depends on PEBS/data-latency support for the load-latency series and complements `cache.json`/`pipeline.json` by adding sampled threshold views instead of only aggregate counts.
- Risks/study notes: The `LOAD_LATENCY_GT_*` family all shares one base event plus different MSR thresholds; consumers must program only one thresholded interpretation at a time per counter context. RTM/TSX entries mix speculative and retired semantics, so direct comparison across families is unsafe.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/metricgroups.json`
- Purpose: Metadata dictionary of Tiger Lake metric-group names to short descriptions, mostly for Top-down Microarchitecture Analysis and related thematic bundles.
- Important symbols/config: Contains high-level labels (`Frontend`, `Backend`, `MemoryBound`, `Flops`, `Power`, `TopdownL1`-`TopdownL6`) and many lower-level `tma_*_group` names that classify contributing metrics rather than define formulas.
- Dependencies/integration: Depends on metric definitions existing elsewhere; this file is grouping metadata only. It ties the event corpus into perf’s presentation layer by naming rollups and issue-focused bundles.
- Risks/study notes: No formulas or event references are present here, so it cannot stand alone for metric derivation. There is visible duplication/near-duplication (`MachineClears` vs `Machine_Clears`, `Mem` vs `Memory_*`, `TopdownL*` and `tma_L*_group`), which downstream UI must normalize carefully.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/other.json`
- Purpose: Small Tiger Lake miscellaneous table for AVX license-level power state tracking and one offcore-response streaming-store event.
- Important symbols/config: `CORE_POWER.LVL{0,1,2}_TURBO_LICENSE` partitions runtime by AVX/non-AVX turbo-license level using event `0x28` with different `UMask`s; `OCR.STREAMING_WR.ANY_RESPONSE` is an MSR-filtered offcore-response event with paired `EventCode` and `MSRIndex`.
- Dependencies/integration: Depends on the same offcore-response MSR programming model used in `cache.json`; power-license counters complement `floating-point.json` because vector width/intensity can explain shifts between license levels.
- Risks/study notes: The file is sparse but semantically dense; license-level events are easy to misuse as direct instruction counters when they are actually cycle residency measures.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/pipeline.json`
- Purpose: Tiger Lake broad pipeline/core execution table: clocks, branch retire/mispredicts, cycle-activity and execution utilization, issue/dispatch/retire flow, machine clears, RS/resource stalls, LSD, and Topdown slot counters.
- Important symbols/config: Core architectural anchors are `INST_RETIRED.*`, `CPU_CLK_UNHALTED.*`, `TOPDOWN.SLOTS`/`TOPDOWN.SLOTS_P`, `UOPS_ISSUED.*`, `UOPS_EXECUTED.*`, `UOPS_RETIRED.*`, `BR_*`, `EXE_ACTIVITY.*`, `RESOURCE_STALLS.*`, and `INT_MISC.*`. Several fixed counters are explicitly named (`Fixed counter 0/1/2/3`), making this file central to metric denominators.
- Dependencies/integration: Depends on the counter inventory from `counter.json` and feeds nearly every higher-level metric family named in `metricgroups.json`. It also complements `frontend.json`, `cache.json`, and `memory.json` by providing denominators and pipeline-state views.
- Risks/study notes: This file mixes architectural events, model-specific events, alias pairs, occupancy counters, thresholded counters, and inverted conditions. Interpretation errors are likely if a consumer ignores `CounterMask`, `Invert`, `EdgeDetect`, or the distinction between per-thread and per-core accounting.
