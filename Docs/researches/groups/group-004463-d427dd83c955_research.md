## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/cache.json`
Defines Arrow Lake cache/memory-hierarchy PMU events for `perf`, spanning `cpu_atom`, `cpu_core`, and `cpu_lowpower`. It is data, not logic: each object encodes event selector state (`EventCode`, `UMask`, optional `CounterMask`, `MSRIndex`/`MSRValue`, `Data_LA`) plus user-facing naming and descriptions.

Important symbols/configuration are the repeated cache families: `L1D_*`, `L2_*`, `LONGEST_LAT_CACHE.*`, `MEM_*`, `OFFCORE_REQUESTS*`, `OCR.*`, `SW_PREFETCH_ACCESS.*`, and topdown-facing events like `TOPDOWN_FE_BOUND.ICACHE`. Offcore/OCR records are ABI-relevant because they require paired event codes (`0x2A,0x2B`) and response-filter MSRs (`0x1a6,0x1a7`); latency-threshold events use `MSRIndex 0x3F6`; some retired-memory events set `Data_LA=1`, implying load-address/PEBS-style sampling support.

Integration role: this file is a catalog consumed by perf’s x86 PMU event parser so users can request symbolic events instead of raw encodings. The file also bridges heterogeneous Arrow Lake PMUs by reusing event names across units while changing encodings, descriptions, and sometimes semantics.

Main risks are data-quality and semantic drift. There are many aliases and near-duplicates (`L2_REQUEST.ALL` vs `L2_RQSTS.ANY`, repeated names across units, same event names with different `SampleAfterValue`s or descriptions), and some events are only meaningful with PEBS or specific counters. For study, group the file by mechanism: cache fills/evictions, outstanding misses/stalls, retired load/store source attribution, offcore response filters, and topdown/frontend-tagged memory pressure.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/floating-point.json`
Defines Arrow Lake floating-point and vector arithmetic PMU events across `cpu_atom`, `cpu_core`, and `cpu_lowpower`. It mixes execution-resource events, retired-op counting, assists, and divider activity.

Key configuration fields are standard PMU selectors plus deprecation metadata. Core-side event families include `FP_ARITH_DISPATCHED.*`, `FP_ARITH_OPS_RETIRED.*`, deprecated `FP_ARITH_INST_RETIRED.*`, and `ASSISTS.*`; atom/lowpower add `FP_FLOPS_RETIRED.*`, `FP_INST_RETIRED.*`, `FP_VINT_UOPS_EXECUTED.*`, `ARITH.FPDIV_*`, `MACHINE_CLEARS.FP_ASSIST`, and `UOPS_RETIRED.FPDIV`. Several descriptions explicitly require MXCSR `DAZ`/`FTZ` for valid retired-op accounting.

Integration role: this feeds perf’s symbolic event database for FP throughput, divider pressure, vector-port utilization, and FP assist diagnosis. The file also exposes architectural differences: `cpu_core` emphasizes operation-weighted retirement and dispatch-port visibility, while atom/lowpower emphasize instruction and uop retirement plus coarse FLOP classes.

Risks: multiple aliases and deprecated names must remain stable for old perf scripts; event names reused across units do not mean equal semantics or equal `EventCode`; some descriptions are inconsistent or sparse, especially lowpower aliases. Study notes: separate “what retired” (`FP_*RETIRED*`) from “where it executed” (`FP_ARITH_DISPATCHED`, `FP_VINT_UOPS_EXECUTED`) and “why it was expensive” (`ARITH.FPDIV_*`, `ASSISTS.*`, `MACHINE_CLEARS.FP_ASSIST`).

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/frontend.json`
Catalogs Arrow Lake frontend PMU events: branch resteers/BACLEARS, decode restrictions, icache/ITLB pressure, DSB/MITE/MS source attribution, and frontend-retired tagging events. It covers all three unit types but the richest topdown-style tagging appears on `cpu_core`.

Important symbols/configuration include `BACLEARS.*`, `DECODE.*`, `DSB2MITE_SWITCHES.*`, `IDQ.*`, `IDQ_BUBBLES.*`, `ICACHE*`, `MS_DECODED.*`, and the large `FRONTEND_RETIRED.*` family. The `FRONTEND_RETIRED.*` core events are notable because many require `MSRIndex 0x3F7` with distinct `MSRValue` filters, making them more like parameterized PEBS/PDIST selectors than plain event+umask pairs. `CounterMask`, `EdgeDetect`, and `Invert` are also used here for cycle-threshold and transition-style measurements.

Integration role: this file underpins symbolic perf access to frontend bottleneck analysis and topdown “frontend bound” drilldown, especially by distinguishing fetch bandwidth, fetch latency, DSB misses, icache misses, ITLB/STLB misses, and microcode-sequencer flows.

Risks are high because names are overloaded across units and some atom/lowpower events are “tagged retired instructions” while core events are true PDIST-filtered retired subsets; a tool that assumes identical semantics from identical names would misreport. Study notes: read this file in layers: resteer causes (`BACLEARS`, unknown branches), delivery source (`IDQ.*`, `DSB2MITE_SWITCHES`), starvation (`IDQ_BUBBLES.*`), then retired attribution (`FRONTEND_RETIRED*` and `FRONTEND_RETIRED_SOURCE.*`).

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/memory.json`
Defines Arrow Lake memory-ordering and load-latency events outside the broader cache catalog, with emphasis on load-buffer head stalls, machine clears, latency-threshold sampling, misalignment/page-split tracking, and selected offcore/L3-miss filters.

The dominant family is `LD_HEAD.*`, which decomposes oldest-load stalls into L1 miss, WCB full, store address/data blocking, page walks, and “other”; many variants add `_AT_RET`, indicating overlap with retirement blockage. Core-specific latency sampling uses `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` and `STORE_SAMPLE`, configured via `MSRIndex 0x3F6` plus threshold `MSRValue`s and `Data_LA=1`. The file also includes offcore/OCR memory filters (`OCR.DEMAND_DATA_RD.DRAM`, `OCR.*L3_MISS`, `OFFCORE_REQUESTS*L3_MISS*`) that depend on response MSRs.

Integration role: this is perf’s data source for memory-latency sampling and fine-grained load-head stall diagnosis, complementing the broader cache/offcore events in `cache.json`. It appears tuned for both topdown memory-bound analysis and PEBS-style latency profiling.

Risks: the same conceptual event exists in different unit namespaces with different precision and wording; threshold events are only valid on specific counters and require the MSR threshold to be programmed exactly; several atom/lowpower `LD_HEAD` masks are easy to misuse because names differ only by `_AT_RET`. Study notes: first distinguish occupancy/stall-cycle events (`LD_HEAD.*`) from sampled retired-latency events (`MEM_TRANS_RETIRED.*`), then treat OCR/offcore filters as a separate response-class mechanism.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/metricgroups.json`
Provides a flat JSON object mapping metric-group names to short descriptions. Unlike the other files, it contains no PMU encodings; it is grouping metadata.

Important contents are the large families of group keys: high-level user buckets (`Frontend`, `Backend`, `Compute`, `MemoryBound`, `Flops`), topdown level groups (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), and many issue/category-specific `tma_*_group` names. The values are mostly boilerplate strings pointing back to the top-down spreadsheet, with a few explicit descriptions for topdown levels and issue-group relationships.

Integration role: this likely labels or organizes metric formulas defined elsewhere in the Arrow Lake perf event set. It is glue metadata for grouping metrics in reports/UI rather than for programming PMU hardware.

Risk is mostly maintainability: the file is highly redundant, carries multiple naming conventions for similar concepts (`TopdownL*` and `tma_L*_group`, `MachineClears` and `Machine_Clears`), and offers little semantic detail beyond external spreadsheet references. Study notes: treat it as a vocabulary registry; the meaningful structure is in the keys, not the repeated descriptions.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/other.json`
Holds miscellaneous Arrow Lake PMU events that do not fit cleanly into cache/frontend/floating-point buckets: assists, bus locks, dynamic prefetch throttling, streaming-store OCR filters, XQ fullness/promotion, and a deprecated LBR alias.

Important symbols/configuration include `ASSISTS.HARDWARE` and `ASSISTS.PAGE_FAULT`; `BUS_LOCK.*` for atom; `DYNAMIC_PREFETCH_THROTTLER.LEVEL*`; streaming-write offcore response filters (`OCR.*STREAMING_WR.*`) using `MSRIndex 0x1a6,0x1a7`; `XQ.FULL`; and atom-only `XQ_PROMOTION.*`. The deprecated `LBR_INSERTS.ANY` aliases `MISC_RETIRED.LBR_INSERTS`, so name compatibility matters even though the canonical event is elsewhere.

Integration role: this is the catch-all event catalog that still matters for perf users diagnosing locks, prefetch-throttling policy, streaming stores, and external-queue behavior. It complements the more domain-focused JSON files by exposing hardware features that cross subsystem boundaries.

Risks: because this file mixes unrelated mechanisms, semantic consistency is weak and unit coverage is uneven; some events exist only for `cpu_atom`, some only for `cpu_core`, and identical OCR names can appear here and in other files with different counter domains. Study notes: separate three classes when reading it: exception/assist signals, queue/lock contention, and MSR-filtered offcore streaming-store events.
