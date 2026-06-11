## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/metricgroups.json`
- Purpose: string map from metric-group key to short description; this is metadata, not event encoding.
- Important symbols: broad spreadsheet-derived groups (`Backend`, `Frontend`, `MemoryBound`, `Pipeline`, `Summary`), explicit topdown levels (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), and many `tma_*_group` contributor buckets plus `tma_issue*` issue tags.
- Dependencies/integration: useful only if other Lunarlake metric definitions reference these exact keys; path placement under `tools/perf/pmu-events` suggests perf uses it to label/group derived metrics.
- Risks: many near-duplicates and aliases (`MachineClears` vs `Machine_Clears`, `MemoryBW` vs `Memory_BW`, `load_store_bound` vs `Load_Store_Miss`) make drift and typo breakage likely; most descriptions are generic provenance text rather than semantic definitions.
- Study notes: treat this as the vocabulary layer for TMA grouping; the explicit level-group entries are the highest-signal part.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/other.json`
- Purpose: miscellaneous Lunarlake PMU event catalog outside the main thematic files.
- Important symbols/config: mixed `cpu_core` and `cpu_atom` events; raw encodings via `EventCode`/`UMask`; offcore response filters via `MSRIndex`/`MSRValue` on `OCR.*`; examples include `ASSISTS.*`, `BUS_LOCK.*`, `DYNAMIC_PREFETCH_THROTTLER.*`, `OCR.*`, `XQ.*`, and `XQ_PROMOTION.*`.
- Dependencies/integration: these definitions plug into perf’s x86 PMU tables and rely on the matching PMU unit type plus, for `OCR.*`, extra MSR programming support.
- Risks: same event family may have different encodings or unit coverage across `cpu_atom` and `cpu_core`; OCR filters are easy to misuse because the event name alone is insufficient without the paired MSR mask.
- Study notes: the file is a catch-all; group events mentally by assist/locking, prefetch throttling, offcore response filtering, and queue-pressure/promotion behavior.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/pipeline.json`
- Purpose: the main Lunarlake pipeline/front-end/back-end/branch/topdown event inventory.
- Important symbols/config: large families include `ARITH.*`, `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`, `CPU_CLK_UNHALTED.*`, `EXE_ACTIVITY.*`, `INT_MISC.*`, `LSD.*`, `MACHINE_CLEARS.*`, `MEMORY_STALLS.*`, `TOPDOWN.*`, `UOPS_*`, and `INST_RETIRED.*`; fixed counters and programmable counters are both used, and some precise-cost events are exposed as `*_COST`.
- Dependencies/integration: several events depend on architectural fixed counters, PEBS/precise-retire-latency behavior, MSR side configuration (`MSRIndex 0x3F7` in some cases), or PMU-specific unit selection (`cpu_atom` vs `cpu_core`).
- Risks: this file mixes aliases, deprecated events, unit-specific duplicates, and counter-restricted events (`Counter: "0"` or `"3"` in places); using the wrong unit or assuming identical semantics across atom/core will produce incorrect analysis.
- Study notes: this is the backbone for Lunarlake TMA and branch analysis. Read it by family, not linearly, and pay attention to whether a counter reports cycles, slots, occurrences, or retired instructions/uops.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/uncore-interconnect.json`
- Purpose: minimal Lunarlake uncore interconnect PMU definition.
- Important symbols/config: single `SANTA` event `UNC_CLOCK.SOCKET`, fixed counter (`Counter: "FIXED"`), package-scoped (`PerPkg: "1"`), `EventCode: 0xff`.
- Dependencies/integration: requires the `SANTA` uncore PMU block; likely serves as a base clock/reference for interconnect-level measurements.
- Risks: only one event is exposed here, so tooling that expects richer interconnect coverage must look elsewhere; package scope means it is not comparable to per-core counters without normalization.
- Study notes: treat this as a socket/UCLK timebase, not a workload classification signal.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/uncore-memory.json`
- Purpose: Lunarlake integrated-memory-controller (`iMC`) uncore memory traffic and thermal counters.
- Important symbols/config: `UNC_M_CAS_COUNT_RD`, `UNC_M_CAS_COUNT_WR`, `UNC_M_TOTAL_DATA`, plus experimental thermal state indicators `UNC_M_DRAM_THERMAL_HOT/WARM`; all are `PerPkg: "1"` on counters `0..4`.
- Dependencies/integration: package-level uncore PMU data for DRAM bandwidth/accounting; `UNC_M_TOTAL_DATA` explicitly counts 32-byte chunks per DDR channel.
- Risks: counts are not directly bytes or requests without scaling; thermal events are flagged `Experimental`, so stability/portability is lower.
- Study notes: `CAS_COUNT_*` is command-oriented, `TOTAL_DATA` is transfer-oriented; do not mix them without a clear derived-metric formula.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/virtual-memory.json`
- Purpose: Lunarlake TLB/page-walk/translation-miss PMU definitions for load, store, and instruction sides.
- Important symbols/config: `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB*`, `PAGE_WALKER_LOADS.*`, `LD_BLOCKS.DTLB_MISS`, `LD_HEAD.DTLB_MISS*`, and `TLB_FLUSHES.STLB_ANY`; many names exist in both `cpu_atom` and `cpu_core` forms with different event codes.
- Dependencies/integration: depends on PMH/page-walk machinery and page-size-aware accounting; descriptions explicitly mention completed walks, active walk cycles, outstanding walk depth, STLB hits, and faults/EPT inclusion in some atom events.
- Risks: same symbolic name can map to different encodings/semantics across units; walk counts may include page faults and prefetch-related activity, so they are not pure “application miss” counters.
- Study notes: separate the data-side load/store families from instruction-side ITLB families; `*_WALK_ACTIVE` is cycle-based, `*_WALK_PENDING` is depth-per-cycle, and `*_WALK_COMPLETED*` is occurrence-based.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/cache.json`
- Purpose: Meteorlake cache/memory/offcore PMU catalog spanning L1/L2/L3, retired memory ops, offcore requests, and OCR filters.
- Important symbols/config: major families are `L1D_PEND_MISS.*`, `L2_LINES_*`, `L2_REQUEST.*`/`L2_RQSTS.*` aliases, `LONGEST_LAT_CACHE.*`, `MEM_*RETIRED*`, `MEM_LOAD_*`, `MEM_UOPS_RETIRED.LOAD_LATENCY_GT_*`, `OCR.*`, `OFFCORE_REQUESTS*`, `OFFCORE_REQUESTS_OUTSTANDING.*`, `SQ_MISC.BUS_LOCK`, and `SW_PREFETCH_ACCESS.*`; many retired-load/store events carry `Data_LA: "1"`, and OCR events use `MSRIndex`/`MSRValue`.
- Dependencies/integration: mixes `cpu_core` and `cpu_atom` PMUs in one file; some events require PEBS or threshold MSR programming, especially the load-latency buckets.
- Risks: heavy aliasing and mixed-unit duplication can hide semantic differences; offcore/OCR events are unusable without their MSR filter programming; some metrics are limited to narrow counter subsets (`0..3` or `0..1`).
- Study notes: read by layer: L1 pending pressure, L2 request/fill/evict behavior, LLC/offcore sourcing, then retired-memory attribution. The PEBS-friendly `Data_LA` and latency-threshold events are the most ABI/tooling-sensitive entries here.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/floating-point.json`
- Purpose: Meteorlake floating-point/vector arithmetic PMU definitions covering divider use, assists, dispatched FP work, retired FP instruction mix, and flop accounting.
- Important symbols/config: `ARITH.FPDIV_ACTIVE` for atom/core, `ASSISTS.FP`, `ASSISTS.SSE_AVX_MIX`, `FP_ARITH_DISPATCHED.*` port aliases, `FP_ARITH_INST_RETIRED.*` width/type buckets, `FP_FLOPS_RETIRED.*`, `FP_INST_RETIRED.*`, `FP_VINT_UOPS_EXECUTED.STD`, `MACHINE_CLEARS.FP_ASSIST`, and `UOPS_RETIRED.FPDIV`.
- Dependencies/integration: core and atom use different event families for similar concepts; several `FP_ARITH_INST_RETIRED.*` descriptions explicitly require MXCSR `DAZ` and `FTZ` flags to be set for intended use.
- Risks: alias/deprecation pairs (`DP` vs `FP64`, `SP` vs `FP32`) and port-name aliases (`PORT_0` vs `V0`) can cause duplicate reporting; “flops” vs “instructions retired” vs “uops retired” are different measures and should not be mixed casually.
- Study notes: use retired-instruction buckets for width/mix analysis, divider/assist events for pathologies, and `FP_FLOPS_RETIRED.*` when operation-count weighting matters.
