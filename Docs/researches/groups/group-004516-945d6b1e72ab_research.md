## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/cache.json`
- Purpose: Sandy Bridge core cache/offcore PMU event table for `perf`, spanning L1D/L2 activity, LLC references/misses, PEBS memory-load/source events, and a very large `OFFCORE_RESPONSE.*` matrix.
- Important fields: `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `AnyThread`, `PEBS`, and for offcore filters `MSRIndex`/`MSRValue`; several events are counter-constrained (`Counter: "2"` for `L1D_PEND_MISS.*`, fixed programmable subsets elsewhere).
- Dependencies/integration: depends on Sandy Bridge PMU semantics and offcore response MSRs `0x1a6/0x1a7`; this data is consumed by perf’s pmu-events loader so higher-level metrics can reference symbolic names instead of raw encodings.
- Risks/study notes: this file is encoding-heavy and typo-prone; small mistakes in `MSRValue`, `UMask`, or counter affinity silently misprogram events. Study it in clusters: L1/L2 events, `MEM_LOAD_UOPS*` PEBS source attribution, then `OFFCORE_REQUESTS*` and `OFFCORE_RESPONSE*` filters.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/counter.json`
- Purpose: declares counter inventory per PMU unit for Sandy Bridge.
- Important symbols/config: `core` has `3` fixed and `4` generic counters; uncore `ARB` has `1` fixed and `2` generic; `CBOX` has `2` generic and no fixed counters.
- Dependencies/integration: unit names match event files that declare `Unit` such as `ARB` and `CBOX`; perf can use this to validate scheduling and multiplexing expectations.
- Risks/study notes: if unit names drift from uncore event files or hardware reality, perf scheduling errors become hard to diagnose. Treat this as the capacity model for the surrounding JSON catalogs.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/floating-point.json`
- Purpose: catalogs floating-point/SIMD execution and assist events for Sandy Bridge, including x87, SSE, AVX-128, AVX-256, and transition penalties.
- Important symbols/config: `FP_ASSIST.*` captures exceptional assists; `FP_COMP_OPS_EXE.*` and `SIMD_FP_256.*` approximate FP work mix; `OTHER_ASSISTS.AVX_TO_SSE` and `SSE_TO_AVX` expose expensive vector-mode transitions.
- Dependencies/integration: feeds perf event lookup and several derived metrics in `snb-metrics.json` such as `tma_fp_scalar`, `tma_fp_vector`, and `tma_x87_use`.
- Risks/study notes: these are issued/executed-uop style events, not pure retired instruction counts, so they are approximate inputs to workload characterization. Pay attention to vector width split: 128-bit work is under `FP_COMP_OPS_EXE.*`, 256-bit under `SIMD_FP_256.*`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/frontend.json`
- Purpose: front-end PMU event table covering branch resteers, I-cache behavior, DSB/MITE transitions, IDQ delivery, and microcode-sequencer participation.
- Important symbols/config: `BACLEARS.ANY`, `DSB2MITE_SWITCHES.*`, `ICACHE.*`, many `IDQ.*` variants, and `IDQ_UOPS_NOT_DELIVERED.*`; several use `CounterMask`, `Invert`, or `EdgeDetect` to turn the same base event into cycle/occurrence thresholds.
- Dependencies/integration: these names are direct inputs to top-down frontend metrics in `snb-metrics.json`, especially `tma_frontend_bound`, `tma_fetch_latency`, `tma_fetch_bandwidth`, `tma_dsb_switches`, and `tma_ms_switches`.
- Risks/study notes: many `IDQ` aliases share `EventCode 0x79` and differ only by masks/flags, so misreading them is easy. Separate “uops count” events from “cycles with condition” events when studying or debugging formulas.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/memory.json`
- Purpose: memory-latency and DRAM-facing event catalog, mixing machine clears, precise retired-load latency thresholds, misalignment, DRAM offcore responses, and LLC-miss page-walk visibility.
- Important symbols/config: `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` all use `Counter: "3"`, `PEBS: "2"`, and latency-threshold MSR `0x3F6`; `OFFCORE_RESPONSE.*.LLC_MISS.DRAM` entries use `MSRIndex 0x1a6,0x1a7`.
- Dependencies/integration: depends on PEBS support and offcore response filter programming; derived metrics such as `tma_dram_bound`, `tma_mem_bandwidth`, and `tma_mem_latency` consume related symbols.
- Risks/study notes: the latency events are special-programming cases and only valid on PMC3, making them easy to oversubscribe. The offcore DRAM subset overlaps conceptually with broader cache/offcore files, so use exact event names rather than category intuition.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/metricgroups.json`
- Purpose: string taxonomy for metric grouping, mostly mapping group identifiers to short descriptions.
- Important symbols/config: includes generic presentation groups (`Power`, `Frontend`, `MemoryBW`), top-down hierarchy labels (`TopdownL1`..`TopdownL6`, `tma_L*_group`), and issue-focused buckets like `tma_issueFB`, `tma_issueMC`, `tma_issueTLB`.
- Dependencies/integration: referenced by `MetricGroup` fields in `snb-metrics.json`; this file carries naming/organization metadata rather than formulas.
- Risks/study notes: it does not validate semantics, only labels them, so stale or duplicated group names can silently fragment UI/reporting. Read it as the controlled vocabulary for metric presentation.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/other.json`
- Purpose: small misc event set for privilege-level cycles, hardware prefetch request misses, and lock-duration accounting.
- Important symbols/config: `CPL_CYCLES.RING0/RING123`, `HW_PRE_REQ.DL1_MISS`, and `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION`.
- Dependencies/integration: complements larger thematic files by exposing events that do not fit cleanly into cache/pipeline/frontend buckets; can support OS/kernel-utilization or locking investigations.
- Risks/study notes: coverage is intentionally narrow, so absence of a related event here does not imply lack of Sandy Bridge support elsewhere. `LOCK_CYCLES.*` overlaps conceptually with lock events in `cache.json`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/pipeline.json`
- Purpose: main core-pipeline catalog for execution, branches, cycles, issue/dispatch/retire, stalls, LSD, machine clears, load blocking, and resource contention.
- Important symbols/config: architectural anchors include `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.*`, `UOPS_ISSUED.ANY`, `UOPS_RETIRED.RETIRE_SLOTS`; branch families split speculative execution (`BR_INST_EXEC.*`, `BR_MISP_EXEC.*`) from retired/PEBS (`BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`).
- Dependencies/integration: this is the backbone for many top-down formulas in `snb-metrics.json`; fixed counters and `AnyThread` variants matter for SMT-aware expressions like `tma_info_core_core_clks`.
- Risks/study notes: some event names are aliases around the same raw event with different qualifiers, and several formulas depend on exact domain assumptions (`thread` vs `core`, speculative vs retired). Study by subsystem: clocks/retire, branch prediction, memory blocking, resource stalls, then uop flow.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/snb-metrics.json`
- Purpose: derived metric definitions for Sandy Bridge, ranging from residency/power and summary counters to full top-down microarchitecture analysis formulas.
- Important symbols/config: each metric defines `MetricName`, `MetricExpr`, `MetricGroup`, and often `MetricThreshold`; formulas reference symbolic events plus perf expression features like `if`, `min`, escaped event selectors, and `#SMT_on`/`#core_wide`/system constants.
- Dependencies/integration: tightly coupled to the raw event names from the other JSON files and to `metricgroups.json` for grouping; exposes ready-to-use performance diagnoses such as `tma_frontend_bound`, `tma_memory_bound`, `tma_dram_bound`, `tma_microcode_sequencer`, and summary metrics like IPC/GFLOPS.
- Risks/study notes: formulas are heuristic and architecture-specific, not ground truth. Small event renames or semantic changes elsewhere would break expressions; when studying, separate base “info” metrics from top-down L1/L2/L3 categories and note `NO_GROUP_EVENTS` constraints.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/uncore-cache.json`
- Purpose: Sandy Bridge uncore CBox/L3 cache event catalog for lookup state classification and cross-snoop responses.
- Important symbols/config: all entries declare `Unit: "CBOX"` and `PerPkg: "1"`; `UNC_CBO_CACHE_LOOKUP.*` partitions requests by request type and MESI result, while `UNC_CBO_XSNP_RESPONSE.*` partitions snoop outcomes by source (`XCORE`, `EXTERNAL`, `EVICTION`) and hit type.
- Dependencies/integration: depends on `counter.json` capacity for `CBOX`; complements core-side LLC/offcore events with package-scoped uncore visibility.
- Risks/study notes: uncore events have different scope and scheduling rules from core PMU events, so mixing them in analysis requires care. The `UMask` encodings are dense bitfields; read naming first, encoding second.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/uncore-interconnect.json`
- Purpose: Sandy Bridge uncore arbiter/interconnect event catalog for tracker occupancy, request counts, writes/evictions, coherency traffic, and socket clocking.
- Important symbols/config: all events use `Unit: "ARB"` and `PerPkg: "1"`; `UNC_ARB_TRK_OCCUPANCY.*` exposes outstanding-request pressure, `UNC_ARB_TRK_REQUESTS.*` and `UNC_ARB_COH_TRK_REQUESTS.ALL` count traffic classes, and `UNC_CLOCK.SOCKET` is the package fixed clock source.
- Dependencies/integration: paired with `counter.json`’s `ARB` inventory and referenced by system-level metrics in `snb-metrics.json`, especially socket clocks and DRAM bandwidth utilization.
- Risks/study notes: occupancy events are weighted or thresholded, not simple request totals, so they should not be compared directly with request counters. Package scope means values aggregate more than a single core’s behavior.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/virtual-memory.json`
- Purpose: TLB/page-walk event table covering DTLB loads/stores, ITLB, EPT walks, and explicit TLB flush activity.
- Important symbols/config: `DTLB_*_MISSES.*` and `ITLB_MISSES.*` consistently expose miss-causes-walk, STLB hit, walk completed, and walk duration; `EPT.WALK_CYCLES` is virtualization-specific; `TLB_FLUSH.*` and `ITLB.ITLB_FLUSH` expose invalidation activity.
- Dependencies/integration: feeds TLB-related metrics in `snb-metrics.json` such as `tma_dtlb_load` and `tma_itlb_misses`; relies on the same perf pmu-events name-to-encoding pipeline as the other JSON tables.
- Risks/study notes: load/store/ITLB families look intentionally parallel, which helps comparison but also makes copy/paste errors hard to spot. Distinguish walk count events from walk duration events when reasoning about latency versus frequency.
