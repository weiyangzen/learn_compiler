## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json`
Defines derived Haswell `perf` metrics rather than raw PMU events. The file is the top-down analysis layer: power/C-state residency, SMT/utilization summaries, frontend/backend breakdowns, cache/memory bottlenecks, port pressure, and many advisory thresholded metrics.

Important symbols are `MetricName`, `MetricExpr`, `MetricGroup`, optional `MetricThreshold`, `MetricConstraint`, and `ScaleUnit`. `MetricExpr` depends heavily on raw event names from the Haswell event JSONs in this prompt (`BR_*`, `IDQ_*`, `UOPS_*`, `MEM_*`, `DTLB_*`, `OFFCORE_*`, `UNC_*`) plus perf pseudo-events like `msr@tsc@`, `power@energy-pkg@`, `duration_time`, `cstate_*`, and topology variables like `#SMT_on`, `#core_wide`, `#num_dies`, `#num_cpus_online`.

Integration role is central: `perf stat`/metric evaluation uses these expressions and group tags to present high-level performance diagnoses. The `MetricGroup` strings tie directly into [metricgroups.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/metricgroups.json), and many metrics recursively depend on other metrics in this same file (`tma_backend_bound`, `tma_memory_bound`, `tma_fetch_latency`, etc.).

Main risks are expression fragility and architecture specificity. Many formulas assume Haswell port layout, fixed pipeline width, SMT semantics, offcore encodings, or uncore availability; `NO_GROUP_EVENTS` and `NO_GROUP_EVENTS_SMT` indicate scheduling constraints that can break collection if ignored. Study notes: start with the Level 1 metrics (`tma_frontend_bound`, `tma_bad_speculation`, `tma_backend_bound`, `tma_retiring`), then follow the `TopdownL2`/`L3` descendants to see how the file decomposes stall sources.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/memory.json`
Defines raw Haswell memory-adjacent events, especially TSX/HLE/RTM transactional memory, machine clears from memory ordering, load-latency PEBS sampling, misaligned references, and a large set of filtered `OFFCORE_RESPONSE.*L3_MISS*` events.

Important configuration fields are `EventCode`, `UMask`, `Counter`, `PEBS`, `Data_LA`, `MSRIndex`, `MSRValue`, `Errata`, and `SampleAfterValue`. The `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` events are notable because they require `Counter: 3`, `PEBS: 2`, `Data_LA: 1`, and programming `MSR 0x3F6` with a latency threshold. The `OFFCORE_RESPONSE.*` entries are also special: they use paired event codes `0xB7, 0xBB` plus model-specific filter MSRs `0x1a6,0x1a7`.

Dependencies are mostly hardware/PMU rules rather than source includes. This file feeds higher-level metrics in [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json), especially around memory-ordering nukes and offcore miss characterization.

Risks are high because many entries carry errata (`HSD65`, `HSD76`, `HSM26`, etc.), precise-sampling restrictions, and counter-placement constraints. Study notes: separate the file mentally into four blocks: HLE/RTM lifecycle counters, `TX_EXEC`/`TX_MEM` abort causes, latency-threshold PEBS loads, and filtered offcore miss responses.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/metricgroups.json`
This is a taxonomy file. It maps short group identifiers used in metric definitions to human-readable descriptions, mostly for Top-down Microarchitecture Analysis and related issue categories.

Important symbols are the group keys themselves: broad user-facing groups like `Backend`, `Frontend`, `MemoryBW`, `Power`, and the structured top-down groups `TopdownL1` through `TopdownL6`, `tma_L1_group` through `tma_L6_group`, plus contributor/issue group tags such as `tma_backend_bound_group` and `tma_issueFB`.

Its primary dependency is [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json), whose `MetricGroup` fields reference these strings. Integration-wise, this file is metadata that lets `perf` label and organize metrics consistently without hardcoding descriptions elsewhere.

Risks are low but semantic drift is possible: duplicated or near-duplicate keys (`MachineClears` vs `Machine_Clears`, `MemoryBW` vs `Memory_BW`, `MemoryLat` vs `Memory_Lat`) can confuse consumers if group normalization is inconsistent. Study notes: this file is best read as the legend for the `MetricGroup` vocabulary used across Haswell metrics.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/other.json`
A very small raw-event file covering privilege-level cycles and split/UC lock duration. It exposes `CPL_CYCLES.RING0`, `CPL_CYCLES.RING0_TRANS`, `CPL_CYCLES.RING123`, and `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION`.

Important configuration points are `CounterMask` plus `EdgeDetect` on `RING0_TRANS`, which converts a cycle-style counter into transition counting, and the shared `EventCode 0x5C`/`0x63` split via `UMask`.

Integration role is narrow: these events provide low-level OS-vs-user and lock-path instrumentation that can be surfaced directly by `perf` or used by external analysis, but the visible metric file here does not heavily consume them.

Main risk is interpretive rather than syntactic: ring-cycle events are easy to misread as time ratios without proper normalization, and split-lock/UC-lock duration is highly workload- and platform-sensitive. Study notes: treat this as a supplemental file, not a core top-down dependency.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/pipeline.json`
Defines a large share of the core pipeline, branch, uop, recovery, resource-stall, machine-clear, and execution-port events used by Haswell metrics. This is one of the main raw-event backbones for top-down analysis.

Key event families include branch execution/retirement (`BR_INST_*`, `BR_MISP_*`), clock/reference events (`CPU_CLK_*`), cycle-activity stall events (`CYCLE_ACTIVITY.*`), retire/issue/execution counters (`INST_RETIRED.*`, `UOPS_ISSUED.*`, `UOPS_EXECUTED.*`, `UOPS_RETIRED.*`), front/back-pressure helpers like `RS_EVENTS.EMPTY_*`, `RESOURCE_STALLS.*`, `INT_MISC.RECOVERY_CYCLES*`, and port-dispatch events `UOPS_DISPATCHED_PORT.PORT_0..7`.

Dependencies are direct: many formulas in [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json) reference these names verbatim. Several entries also encode PMU semantics through `AnyThread`, `CounterMask`, `Invert`, `EdgeDetect`, `PEBS`, and fixed-counter placement.

Risks are concentrated around subtle counting modes. The same base event often appears in thread/core, fixed/programmed, or cycle/occurrence variants; using the wrong one changes metric meaning materially. Several events also carry errata (`HSD30`, `HSD135`, `HSD144`, etc.). Study notes: map this file into subsystems first, then track which exact variants the metric formulas choose.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/uncore-cache.json`
Defines package-level uncore cache-box (`CBOX`) events for LLC lookup states, cross-snoop responses, and the uncore fixed socket clock. It models MESI-state outcomes and snoop traffic seen by the LLC slices.

Important symbols are `Unit: "CBOX"` or `"cbox_0"`, `PerPkg: 1`, two-counter availability for most CBOX events, and event families `UNC_CBO_CACHE_LOOKUP.*`, `UNC_CBO_XSNP_RESPONSE.*`, and `UNC_CLOCK.SOCKET`. The MESI/state-specific naming encodes the coherence outcome in the event name rather than in extra metadata.

Integration role is twofold: direct uncore profiling, and support for metrics such as `tma_info_system_socket_clks`/`UNCORE_FREQ` in [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json).

Risks are platform scope and aggregation. These are per-package uncore events, not per-thread core events, so mixing them with core counters requires careful normalization. Study notes: read the file as coherence-state visibility for LLC slices rather than generic “cache misses”.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/uncore-interconnect.json`
Defines uncore arbitration/interconnect tracker occupancy and request-count events, all package-scoped and attached to `Unit: "ARB"`.

Important symbols are `UNC_ARB_TRK_OCCUPANCY.*`, `UNC_ARB_TRK_REQUESTS.*`, `UNC_ARB_COH_TRK_OCCUPANCY.All`, and `UNC_ARB_COH_TRK_REQUESTS.ALL`. The file distinguishes generic outgoing tracker traffic from coherency-tracker traffic, and uses `CounterMask` to turn occupancy into “cycles with at least one request”.

Dependencies are light but meaningful: [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json) uses `UNC_ARB_TRK_REQUESTS.ALL` and `UNC_ARB_COH_TRK_REQUESTS.ALL` to estimate system DRAM bandwidth use.

Risks are again normalization and scope. These are package-level request/allocation counters, so they cannot be interpreted like per-core bandwidth without topology-aware scaling. Study notes: this file is the interconnect-side complement to uncore-cache and offcore-request core events.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/virtual-memory.json`
Defines TLB, page-walk, EPT-walk, and TLB-flush events for Haswell. It covers DTLB load/store behavior, ITLB misses, PMH walk duration, and walker load sources at different cache levels.

Important event families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `ITLB.ITLB_FLUSH`, `EPT.WALK_CYCLES`, `PAGE_WALKER_LOADS.*`, and `TLB_FLUSH.*`. The file consistently separates “miss causes walk”, “STLB hit”, “walk completed” by page size, and “walk duration”, which makes it directly useful for composing latency and footprint metrics.

Integration role is explicit in [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json): metrics such as `tma_dtlb_load`, `tma_dtlb_store`, `tma_itlb_misses`, and `tma_info_memory_tlb_page_walks_utilization` reference these events.

Risks come from page-size interpretation and virtualization context. Some counters are generic across 4K/2M/1G walks, some are page-size-specific, and the EPT-specific events only matter under nested translation. Study notes: for analysis, pair `*_WALK_DURATION` with `*_STLB_HIT` and `*_WALK_COMPLETED_*` to separate reach from cost.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/cache.json`
Provides Haswell-EP/EX (`haswellx`) cache/offcore/memory-source events. It extends beyond client Haswell with explicit LLC/offcore filters, outstanding-request occupancy, and detailed PEBS memory-source attribution.

Important symbols include `L1D_PEND_MISS.*`, `L2_RQSTS.*`, `L2_TRANS.*`, `LONGEST_LAT_CACHE.*`, `MEM_LOAD_UOPS_*`, `MEM_UOPS_RETIRED.*`, `OFFCORE_REQUESTS.*`, `OFFCORE_REQUESTS_OUTSTANDING.*`, `OFFCORE_RESPONSE.*`, and `SQ_MISC.SPLIT_LOCK`. The `OFFCORE_RESPONSE` block is especially configuration-heavy, using `EventCode 0xB7,0xBB` plus `MSRIndex/MSRValue` filters to encode precise request/response classes.

Dependencies are strong with [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json): many visible formulas reference these names even though the metrics live in the `haswell` directory. This shows the metric layer is shared across close model variants when event names align.

Risks are precision and errata. Many PEBS data-source events carry multiple errata tags and require careful interpretation; offcore outstanding counters also have known errata and specialized counter-mask semantics. Study notes: split the file into cache-fill/evict, request/reference, retired-memory-source, and offcore-filter sections.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/counter.json`
This is capability metadata, not an event list. It declares fixed and generic counter counts per PMU unit for Haswell-EP/EX: `core`, `CBOX`, `HA`, `IRP`, `PCU`, `QPI`, `R2PCIe`, `R3QPI`, `SBOX`, `UBOX`, and `iMC`.

Important symbols are `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. The file states core PMU width (`3` fixed, `4` generic) and the generic counter budget for each uncore block.

Integration role is scheduling/planning metadata for `perf`: it informs multiplexing limits, event-group feasibility, and likely model descriptions. It complements raw event files by describing available hardware slots.

Risk is low, but bad values here would cascade into incorrect grouping or overcommit assumptions. Study notes: use this as the hardware resource table when assessing `NO_GROUP_EVENTS` pressure from metric formulas.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/floating-point.json`
Defines Haswell-EP/EX floating-point and SIMD-assist events. The file is compact but targeted: AVX instruction counting, FP assist categories, SIMD move elimination, and AVX/SSE transition assists.

Important symbols are `AVX_INSTS.ALL`, `FP_ASSIST.*`, `MOVE_ELIMINATION.SIMD_*`, and `OTHER_ASSISTS.AVX_TO_SSE` / `OTHER_ASSISTS.SSE_TO_AVX`. These are useful for explaining heavy-operation and assist-driven slowdowns not visible from generic integer pipeline counters alone.

Dependencies are indirect: [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json) references `OTHER_ASSISTS.ANY_WB_ASSIST` from the core pipeline file, but these floating-point-specific assists would support adjacent tooling or manual drill-down.

Risks are approximation and model behavior. `AVX_INSTS.ALL` explicitly warns it is approximate and may count non-AVX instructions that use 256-bit machinery. Study notes: this file is best used to explain vector-transition penalties or denormal/assist-heavy workloads after top-down analysis points at microcode/heavy operations.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/frontend.json`
Defines Haswell-EP/EX frontend events for branch resteers, I-cache stalls, DSB/MITE delivery, microcode-sequencer delivery, and frontend under-delivery to the allocation stage.

Important event families are `BACLEARS.ANY`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `ICACHE.*`, `IDQ.*`, and `IDQ_UOPS_NOT_DELIVERED.*`. These map closely to high-level frontend metrics such as `tma_fetch_latency`, `tma_fetch_bandwidth`, `tma_dsb`, `tma_mite`, `tma_dsb_switches`, `tma_ms_switches`, and `tma_frontend_bound`.

Integration role is direct and high-value: this file supplies most of the frontend raw counters referenced by [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json). It is the raw-event substrate for decomposing “frontend bound” into specific causes.

Main risks are semantic subtlety and errata. `IDQ` counters mix cycle-count and uop-count views, and some events rely on `CounterMask`, `EdgeDetect`, or `Invert` to change meaning significantly; several also carry `HSD135`. Study notes: learn the delivery pipeline order here: I-cache/BPU -> DSB/MITE/MS -> IDQ -> RAT; the event names mirror that path closely.
