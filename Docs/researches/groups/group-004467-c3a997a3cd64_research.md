## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/bdwde-metrics.json`
- Purpose: defines Broadwell-DE derived perf metrics, mostly top-down microarchitecture analysis (TMA) formulas plus power, SMT, cache/memory, branch, and floating-point summaries.
- Important fields: `MetricName`, `MetricExpr`, `MetricGroup`, optional `MetricThreshold`, `MetricConstraint`, `MetricgroupNoGroup`, `ScaleUnit`, `PublicDescription`. Expressions use raw event names, pseudo-events like `msr@tsc@`, `duration_time`, `power@energy-pkg@`, and conditionals such as `if #SMT_on`.
- Key symbols/configuration: top-level TMA nodes (`tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, `tma_retiring`) feed deeper nodes (`tma_memory_bound`, `tma_core_bound`, `tma_branch_resteers`, `tma_fp_vector_*`, `tma_ports_utilized_*`). Several metrics require ungroupped scheduling via `NO_GROUP_EVENTS` or `NO_GROUP_EVENTS_SMT`.
- Dependencies: heavily depends on event names defined in sibling JSONs such as `pipeline.json`, `cache.json`, `frontend.json`, `floating-point.json`, `memory.json`, and on metric-group names in `metricgroups.json`. Many formulas depend on other derived metrics, so ordering/graph resolution matters.
- Integration role: this is the semantic layer perf exposes to users; raw PMU events become higher-level diagnostics, thresholds, and study groupings for `perf stat`/metric reporting.
- Risks: formulas are architecture-specific heuristics, not direct hardware truths; some ratios can divide by low counts, some values can exceed 100% by design, SMT-sensitive formulas branch on `#SMT_on`, and accuracy depends on multiplexing and counter availability (`tma_info_system_mux` explicitly warns about this).

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/cache.json`
- Purpose: enumerates Broadwell-DE cache, LLC, fill-buffer, offcore-request, and cache-source events used for raw counting and PEBS-assisted memory-source attribution.
- Important fields: `EventName`, `EventCode`, `UMask`, `Counter`, optional `CounterMask`, `AnyThread`, `PEBS`, `Data_LA`, `Errata`, `PublicDescription`. These encode the hardware selector tuple perf must program.
- Key symbols/configuration: includes L1/L2 flow events (`L1D.REPLACEMENT`, `L1D_PEND_MISS.*`, `L2_RQSTS.*`, `L2_TRANS.*`), LLC events (`LONGEST_LAT_CACHE.*`), memory-source retirement events (`MEM_LOAD_UOPS_RETIRED.*`, `MEM_LOAD_UOPS_L3_HIT_RETIRED.*`, `MEM_LOAD_UOPS_L3_MISS_RETIRED.*`), and offcore queue pressure/latency events (`OFFCORE_REQUESTS*`, `OFFCORE_RESPONSE`, `SQ_MISC.SPLIT_LOCK`).
- Dependencies: these raw names are consumed directly by metrics in `bdwde-metrics.json`, especially memory-bound, data-sharing, DRAM-latency, split-load/store, and cache-fill-bandwidth formulas.
- Integration role: supplies the cache/memory substrate for perf’s event database, including PEBS-capable precise load-source events and special offcore programming hooks.
- Risks: several entries carry errata (`BDM100`, `BDE70`, `BDM76`, `BDM35`), `OFFCORE_RESPONSE` requires special MSR pairing, and `AnyThread`/`CounterMask` variants can change semantics significantly from the base event name.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/counter.json`
- Purpose: declares counter inventory per PMU unit for Broadwell-DE core and uncore blocks.
- Important fields: `Unit`, `CountersNumFixed`, `CountersNumGeneric`.
- Key symbols/configuration: core PMU exposes `3` fixed and `4` generic counters; uncore blocks (`CBOX`, `HA`, `IRP`, `PCU`, `R2PCIe`, `UBOX`, `iMC`) expose only generic counters with per-unit counts.
- Dependencies: constrains scheduling feasibility for raw events and derived metrics, especially formulas marked with no-group constraints or those mixing core and uncore sources.
- Integration role: likely informs perf’s multiplexing and grouping logic for this microarchitecture subset.
- Risks: low generic-counter counts make large metric groups expensive or impossible to schedule without multiplexing; mixed core/uncore formulas are especially sensitive.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/floating-point.json`
- Purpose: defines retired FP arithmetic, FP assist, AVX/SSE transition, SIMD move elimination, and SIMD PRF pressure events.
- Important fields: standard event selector fields plus `Errata`, `PEBS`, and detailed public descriptions about how operations are counted.
- Key symbols/configuration: `FP_ARITH_INST_RETIRED.*` splits scalar/vector and width-specific counts; `FP_ASSIST.*` captures x87/SIMD assist classes; `OTHER_ASSISTS.AVX_TO_SSE` and `.SSE_TO_AVX` expose transition penalties; `UOP_DISPATCHES_CANCELLED.SIMD_PRF` targets vector register-file pressure.
- Dependencies: `bdwde-metrics.json` builds FP utilization, FLOP rate, instruction-mix, x87-use, and assist-derived heavy-operation metrics from these names.
- Integration role: converts ISA-level FP behavior into countable PMU events, especially for TMA FP and HPC-oriented summaries.
- Risks: descriptions explicitly note double-counting for DPP/FMA-style instructions; DAZ/FTZ MXCSR configuration affects validity for several FP arithmetic events; transition events also have errata (`BDM30`).

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/frontend.json`
- Purpose: defines frontend pipeline events for branch resteers, icache misses, DSB/MITE/MS delivery, and uop under-delivery into RAT.
- Important fields: standard selector fields plus `CounterMask`, `EdgeDetect`, and `Invert` for cycle-threshold and edge-based variants.
- Key symbols/configuration: `BACLEARS.ANY`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `ICACHE.*`, `IDQ.ALL_*`, `IDQ.MS_*`, and `IDQ_UOPS_NOT_DELIVERED.*` directly support TMA frontend-bound, fetch-latency, fetch-bandwidth, DSB/MITE, and microcode-switch metrics.
- Dependencies: feeds many formulas in `bdwde-metrics.json`, especially `tma_fetch_latency`, `tma_fetch_bandwidth`, `tma_dsb`, `tma_mite`, `tma_ms_switches`, and `tma_frontend_bound`.
- Integration role: provides the low-level event vocabulary for diagnosing instruction delivery, decode source selection, and frontend starvation.
- Risks: similar-looking IDQ events differ by source path, threshold, and cycle-vs-uop semantics; `Invert` and `CounterMask` make correct programming essential; DSB/MITE switch penalties are heuristic and may overlap with sibling causes.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/memory.json`
- Purpose: defines TSX/HLE/RTM transaction outcomes, machine clears due to memory ordering, latency-threshold PEBS load events, misalignment, and transaction-execution side conditions.
- Important fields: in addition to normal event fields, some events use `MSRIndex` and `MSRValue` to program latency thresholds (`MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` on counter `3`).
- Key symbols/configuration: `HLE_RETIRED.*`, `RTM_RETIRED.*`, `TX_EXEC.*`, `TX_MEM.*`, `MACHINE_CLEARS.MEMORY_ORDERING`, `MISALIGN_MEM_REF.*`, and thresholded `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`.
- Dependencies: complements `pipeline.json` machine-clear events and supports lock/contention or transactional-memory analysis; visible metrics file uses `MACHINE_CLEARS.*` more heavily than the explicit TSX counters.
- Integration role: exposes specialized memory-ordering and TSX diagnostics that raw perf users or future metrics can consume.
- Risks: TSX/HLE behavior is feature-dependent, latency-threshold events require extra MSR programming and specific counter placement, and several PEBS latency events list errata (`BDM100`, `BDM35`).

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/metricgroups.json`
- Purpose: central registry of metric-group names to human-readable descriptions.
- Important fields: JSON object keys are group identifiers referenced by `MetricGroup` strings in `bdwde-metrics.json`; values explain the grouping intent.
- Key symbols/configuration: includes broad taxonomies (`Backend`, `Frontend`, `Power`, `Mem`, `SoC`), TMA hierarchy groups (`TopdownL1`-`TopdownL6`, `tma_L1_group`-`tma_L6_group`), and issue/category-specific groups (`tma_issueBW`, `tma_fp_arith_group`, `tma_memory_bound_group`, etc.).
- Dependencies: directly matched by semicolon-delimited `MetricGroup` memberships in the metrics file.
- Integration role: gives perf a stable vocabulary for filtering, organizing, and presenting the large derived-metric set.
- Risks: naming is not fully normalized (`MachineClears` and `Machine_Clears`, `MemoryBW` and `Memory_BW`), so consumers must treat group IDs literally rather than semantically deduplicating.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/other.json`
- Purpose: small auxiliary event set for privilege-level cycle accounting and lock-duration pathologies not covered elsewhere.
- Important fields: standard event selector fields with `CounterMask`/`EdgeDetect` where needed.
- Key symbols/configuration: `CPL_CYCLES.RING0`, `.RING0_TRANS`, `.RING123` distinguish kernel vs non-kernel residency; `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION` captures very expensive UC/split-lock behavior.
- Dependencies: kernel residency concepts overlap with system metrics in `bdwde-metrics.json` (`tma_info_system_kernel_*`), while lock-duration complements lock/cache events in `cache.json`.
- Integration role: fills gaps for OS-mode and lock-path analysis in the Broadwell-DE event set.
- Risks: privilege-cycle events are broad residency counters, not direct work attribution; split-lock/UC-lock events indicate severe pathologies but do not localize root cause by themselves.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/pipeline.json`
- Purpose: defines the core execution/retirement/branch/pipeline event catalog for Broadwell-DE; this is the main dependency base for TMA formulas.
- Important fields: `EventName`, `EventCode`, `UMask`, `Counter`, plus pervasive use of `AnyThread`, `CounterMask`, `EdgeDetect`, `Invert`, `PEBS`, and occasional `Errata`.
- Key symbols/configuration: includes branch execution/retirement/mispredict families (`BR_INST_*`, `BR_MISP_*`), clock/reference counters (`CPU_CLK_UNHALTED.*`, `CPU_CLK_THREAD_UNHALTED.*`), cycle-activity stall buckets (`CYCLE_ACTIVITY.*`), retirement and issue counters (`INST_RETIRED.*`, `UOPS_ISSUED.*`, `UOPS_RETIRED.*`, `UOPS_EXECUTED.*`), dispatch-port usage (`UOPS_DISPATCHED_PORT.*`), assists/blocks (`LD_BLOCKS*`, `OTHER_ASSISTS.ANY_WB_ASSIST`), and backend resource pressure (`RESOURCE_STALLS.*`, `RS_EVENTS.*`).
- Dependencies: `bdwde-metrics.json` references this file extensively for IPC/CPI, top-down categories, branch metrics, port-utilization, backend/memory/core-bound splits, and microcode-related heuristics.
- Integration role: acts as the foundational raw PMU schema for this architecture; other JSONs extend it with domain-specific events, but most derived metrics depend on these names.
- Risks: many events have subtly different per-thread vs any-thread semantics, fixed vs programmable counters, or cycle vs count meanings; some formulas rely on alias-equivalent names (`CYCLE_ACTIVITY.*` variants) and on thresholded/inverted encodings that must be programmed exactly.
