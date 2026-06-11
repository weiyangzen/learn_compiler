## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/frontend.json`
- Purpose: declarative Ice Lake front-end PMU event table for `perf`, covering branch resteers, decode-path behavior, I-cache/iTLB stalls, DSB/MITE/MS delivery, and retired front-end starvation diagnostics.
- Important symbols: `BACLEARS.ANY`, `DECODE.LCP`/`ILD_STALL.LCP` alias pair, `DSB2MITE_SWITCHES.{COUNT,PENALTY_CYCLES}`, `FRONTEND_RETIRED.*` with `MSRIndex: 0x3F7` selector values, `ICACHE_*` alias pairs, `IDQ.{DSB,MITE,MS}_*`, and `IDQ_UOPS_NOT_DELIVERED.*`.
- Dependencies: `icl-metrics.json` directly builds fetch-latency/bandwidth metrics from these names, especially `tma_dsb_switches`, `tma_fetch_latency`, `tma_icache_misses`, `tma_itlb_misses`, `tma_lcp`, `tma_ms_switches`, and `tma_unknown_branches`.
- Integration role: this is source-of-truth event metadata for perf’s x86 Ice Lake PMU database; fields like `CounterMask`, `EdgeDetect`, `Invert`, `MSRIndex`, and `MSRValue` encode the exact hardware programming needed for derived metrics and sampling presets.
- Risks: multiple alias events must stay semantically identical; `FRONTEND_RETIRED.*` entries depend on auxiliary MSR programming and are easy to misuse if tooling ignores selector state; some events count cycles, some transitions, some retired instructions, so mixing them in formulas requires domain discipline.
- Study notes: the file cleanly separates speculative path events (`BACLEARS`, `DSB2MITE_SWITCHES`, `IDQ.*`) from retired-path diagnosis (`FRONTEND_RETIRED.*`), which is useful when tracing whether a front-end problem is transient speculation noise or user-visible stall exposure.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/icl-metrics.json`
- Purpose: large derived-metric catalog for Ice Lake, combining raw PMU events into power, SoC, TSX, IPC/CPI, and full Top-Down Microarchitecture Analysis (TMA) hierarchies from L1 through L6.
- Important symbols/configuration: `MetricExpr` is the core DSL; `MetricGroup`, `MetricgroupNoGroup`, and `DefaultMetricgroupName` control UI grouping; `MetricConstraint: NO_GROUP_EVENTS` marks formulas that should not be auto-grouped; `MetricThreshold` encodes heuristic alerts.
- Dependencies: formulas reference raw event names from `frontend.json`, `pipeline.json`, `memory.json`, `other.json`, and uncore files, plus pseudo-events/functions such as `msr@tsc@`, `power@energy-pkg@`, `cstate_*`, `duration_time`, `#SMT_on`, `#num_dies`, `#num_cpus_online`, and `has_event(...)`. Group labels depend on `metricgroups.json`.
- Integration role: this is the semantic layer that turns PMU counts into actionable analysis. It defines top-level TMA categories (`tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, `tma_retiring`), detailed bottleneck decompositions, and “info” helper metrics for code mix, bandwidth, latency, and branch behavior.
- Risks: the dependency graph is deep and heavily transitive; a missing raw event or group name breaks many downstream metrics. Many formulas are explicitly approximate, mix per-thread/per-core/per-package domains, or rely on guards like `max`, `min`, and `if` to avoid divide-by-zero, so silent interpretation errors are possible even when syntax is valid.
- Study notes: useful reading order is top-down. Start with `tma_*_bound` L1/L2 metrics, then fetch/memory/core subtrees, then bottleneck-estimate composites, then the `tma_info_*` helper metrics that expose the raw behavioral evidence behind the percentages.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/memory.json`
- Purpose: Ice Lake memory/offcore/transactional event table focused on L3-miss stall states, offcore response filters, memory-latency sampling, HLE/RTM retirement, and TSX abort causes.
- Important symbols: `CYCLE_ACTIVITY.{CYCLES_L3_MISS,STALLS_L3_MISS}`, `MACHINE_CLEARS.MEMORY_ORDERING`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` with `Data_LA: 1` and `MSRIndex: 0x3F6`, broad `OCR.*` filter families with paired `EventCode: 0xB7, 0xBB` and `MSRIndex: 0x1a6,0x1a7`, `OFFCORE_REQUESTS.L3_MISS_DEMAND_DATA_RD`, `OFFCORE_REQUESTS_OUTSTANDING.CYCLES_WITH_L3_MISS_DEMAND_DATA_RD`, `HLE_RETIRED.*`, `RTM_RETIRED.*`, `TX_EXEC.*`, and `TX_MEM.*`.
- Dependencies: `icl-metrics.json` consumes some of these directly for memory, synchronization, store, and machine-clear analysis; the OCR entries also complement `other.json`’s `ANY_RESPONSE` variants.
- Integration role: this file supplies the programmable offcore filters and transaction counters that core TMA metrics cannot express with architectural fixed events alone; it is especially relevant for latency/bandwidth attribution beyond private caches.
- Risks: offcore events require correct extra-MSR programming and paired event-code handling; several `DRAM` and `LOCAL_DRAM` entries are identical here, so tooling must rely on the encoded filter rather than the name alone; TSX/HLE events are hardware-feature dependent and can exist in data files even when disabled on a given platform.
- Study notes: distinguish three families here: thresholded load-latency samplers, offcore response classifiers (`OCR.*`), and transactional outcome/abort counters. They serve very different consumers even though they share the same JSON schema.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/metricgroups.json`
- Purpose: mapping of metric-group identifiers to human-readable descriptions for Ice Lake’s derived metrics.
- Important symbols/configuration: top-down hierarchy labels (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), broad domains (`Frontend`, `Backend`, `Mem`, `Power`, `SMT`), and many contributor/issue groups such as `tma_fetch_latency_group`, `tma_issueBW`, and `tma_store_bound_group`.
- Dependencies: `icl-metrics.json` emits semicolon-separated group tokens that are expected to resolve here for presentation and filtering.
- Integration role: purely organizational metadata, but essential for keeping hundreds of metrics navigable in perf UIs and reports.
- Risks: naming is intentionally redundant in places (`MachineClears` vs `Machine_Clears`, `MemoryBW` vs `Memory_BW`), so downstream code must treat keys as exact identifiers, not normalize them casually.
- Study notes: the `tma_*_group` naming convention mirrors the metric tree; the `tma_issue*` keys appear to tag cross-cutting tuning themes rather than strict hierarchy levels.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/other.json`
- Purpose: small supplemental event file for Ice Lake power-license counters and two offcore “any response” classifiers not grouped elsewhere.
- Important symbols: `CORE_POWER.LVL{0,1,2}_TURBO_LICENSE`, `OCR.OTHER.ANY_RESPONSE`, and `OCR.STREAMING_WR.ANY_RESPONSE`.
- Dependencies: `icl-metrics.json` uses the `CORE_POWER.*` events for license-level utilization metrics and `OCR.STREAMING_WR.ANY_RESPONSE` in `tma_streaming_stores`.
- Integration role: fills gaps left by the major category files, especially AVX-related turbo-license accounting and response-class totals needed as denominators or generic request counts.
- Risks: the turbo-license counters reflect power-delivery state, not frequency directly; OCR events again depend on offcore filter MSRs and should not be treated like ordinary single-register PMU events.
- Study notes: this file pairs naturally with `memory.json`: `memory.json` gives filtered DRAM/L3-miss variants, while `other.json` contributes the broader “any response” totals.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/pipeline.json`
- Purpose: the main Ice Lake core-pipeline PMU catalog, covering execution, retirement, speculation recovery, top-down slots, branch behavior, decoder utilization, LSD activity, memory blocking side effects, and uop flow.
- Important symbols: architectural clocks and retirement (`CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`, `TOPDOWN.SLOTS`), speculation/recovery (`INT_MISC.*`, `MACHINE_CLEARS.*`, `BR_*` and `BR_MISP_*`), execution-pressure events (`EXE_ACTIVITY.*`, `RESOURCE_STALLS.*`, `RS_EVENTS.*`, `UOPS_DISPATCHED.*`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, `UOPS_RETIRED.*`), decode/fetch helpers (`INST_DECODED.DECODERS`, `UOPS_DECODED.DEC0`, `LSD.*`, `ILD_STALL.LCP`), and memory-side blockers (`LD_BLOCKS*`, `LOAD_HIT_PREFETCH.SWPF`).
- Dependencies: `icl-metrics.json` is built mostly on this file; several events also complement aliases or sibling definitions in `frontend.json` and `memory.json`.
- Integration role: foundational raw-event source for almost all top-down and IPC/CPI metrics. It defines the count domains that derived formulas must respect: per-thread, per-core, distributed-across-SMT, and fixed architectural counters.
- Risks: count-domain mismatches are the biggest hazard here. Many formulas only make sense because `TOPDOWN.SLOTS`, `CPU_CLK_UNHALTED.DISTRIBUTED`, `CPU_CLK_UNHALTED.THREAD`, and `UOPS_EXECUTED.CORE_*` each encode different sharing semantics. `Invert`, `CounterMask`, and `EdgeDetect` are also critical to exact behavior.
- Study notes: a useful mental model is the uop pipeline triplet: issue (`UOPS_ISSUED.*`), execute (`UOPS_EXECUTED.*`/`UOPS_DISPATCHED.*`), retire (`UOPS_RETIRED.*`). Around that, `INT_MISC` and `MACHINE_CLEARS` explain why useful work stopped, while `TOPDOWN.*` provides the normalized slot denominator.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/uncore-interconnect.json`
- Purpose: package-level uncore interconnect/arbiter traffic counters for Ice Lake.
- Important symbols: `UNC_ARB_COH_TRK_REQUESTS.ALL` and `UNC_ARB_TRK_REQUESTS.ALL`, both on `Unit: "ARB"`, `Counter: "1"`, `PerPkg: "1"`.
- Dependencies: `icl-metrics.json` uses these for `tma_info_system_dram_bw_use`.
- Integration role: provides coarse-grained package traffic totals that complement core-local demand-load/store counters when estimating external bandwidth use.
- Risks: only one exposed counter index suggests multiplexing pressure if both are sampled together; package-scoped values must be normalized carefully before comparing with per-thread TMA fractions.
- Study notes: the coherent/non-coherent split is minimal but important; it lets higher-level metrics approximate total external traffic rather than only core demand loads.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/uncore-other.json`
- Purpose: package-level uncore clock source for Ice Lake.
- Important symbols: `UNC_CLOCK.SOCKET` on `Unit: "CLOCK"`, `Counter: "FIXED"`, `PerPkg: "1"`.
- Dependencies: `icl-metrics.json` uses it for `tma_info_system_socket_clks` and `UNCORE_FREQ`.
- Integration role: supplies the uncore timebase needed to turn package traffic or socket activity into frequency-style or rate-style metrics.
- Risks: this is package-scoped and fixed-function, so it should not be mixed with per-core clocks without explicit normalization.
- Study notes: although tiny, this file is structurally important because uncore metrics need a denominator distinct from `CPU_CLK_UNHALTED.*`.
