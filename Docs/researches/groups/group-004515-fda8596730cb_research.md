## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/other.json`
Purpose: small Rocket Lake PMU event table for power-license state tracking and a pair of offcore-response/OCR events that do not fit the main pipeline or memory taxonomies.

Important symbols/configuration:
- `CORE_POWER.LVL0_TURBO_LICENSE`, `LVL1`, `LVL2` all share `EventCode 0x28` and differ by `UMask` (`0x7`, `0x18`, `0x20`), encoding the core’s current AVX/turbo power license level.
- `OCR.OTHER.ANY_RESPONSE` and `OCR.STREAMING_WR.ANY_RESPONSE` use split `EventCode` values (`0xB7, 0xBB`) plus `MSRIndex`/`MSRValue` programming (`0x1a6,0x1a7`) to select an offcore response filter.
- All entries are limited to programmable counters `0,1,2,3`; `SampleAfterValue` is provided for perf sampling defaults.

Dependencies/integration role:
- `rkl-metrics.json` directly consumes the `CORE_POWER.*` events for power-license utilization metrics and `OCR.STREAMING_WR.ANY_RESPONSE` for `tma_streaming_stores`.
- The OCR entries are also ABI-relevant because they require extra MSR filter state, not just event select/umask.

Risks:
- OCR events are easy to misuse because correct counting depends on the paired MSR filter values being programmed consistently with the event.
- Counter availability is narrower than many core events, so grouping may fail under multiplexing-heavy profiles.
- License-level events reflect power-delivery state, not instruction counts, so they should not be read as direct opcode mix metrics.

Study notes:
- The three `CORE_POWER` levels are the bridge between ISA mix and turbo clipping behavior.
- The OCR entries are worth reading together with any offcore-response handling code because the JSON alone only exposes the selector/filter values.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/pipeline.json`
Purpose: main Rocket Lake core PMU catalog for execution pipeline, branching, retirement, clocking, stalls, decode, issue/execute/retire, topdown slots, and port utilization events.

Important symbols/configuration:
- Architectural/fixed-counter anchors: `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `CPU_CLK_UNHALTED.REF_TSC`, `TOPDOWN.SLOTS`.
- Branch families: `BR_INST_RETIRED.*` and `BR_MISP_RETIRED.*` provide the raw inputs for branch mix and bad-speculation metrics.
- Stall/recovery families: `CYCLE_ACTIVITY.*`, `INT_MISC.*`, `MACHINE_CLEARS.*`, `RESOURCE_STALLS.*`, `RS_EVENTS.*`.
- Frontend/decode families: `ILD_STALL.LCP`, `INST_DECODED.DECODERS`, `LSD.*`.
- Backend/throughput families: `EXE_ACTIVITY.*`, `UOPS_DISPATCHED.PORT_*`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, `UOPS_RETIRED.*`.
- Raw perf config fields include `CounterMask`, `Invert`, and `EdgeDetect`, so many entries are filtered cycle conditions rather than simple event totals.

Dependencies/integration role:
- `rkl-metrics.json` is heavily built on this file; most `tma_*` expressions reference names defined here.
- This file is the core semantic layer that lets perf expose Rocket Lake-specific topdown and pipeline diagnostics without hardcoding event numbers in metric formulas.

Risks:
- Semantics vary by scope: some events are per-thread, some per-core, some fixed-counter only; mixing them incorrectly will skew ratios, especially under SMT.
- Several entries are aliases or near-duplicates (`INST_RETIRED.ANY` vs `ANY_P`, `CPU_CLK_UNHALTED.THREAD` vs `THREAD_P`, `ILD_STALL.LCP` aliasing `DECODE.LCP`).
- Counter constraints differ across entries (`0-3` vs `0-7` vs fixed counters), so large metric groups may multiplex or fail to schedule.
- Some formulas later depend on events not shown here; this file alone does not guarantee a closed metric universe.

Study notes:
- Read this as the raw event substrate for Rocket Lake topdown analysis.
- The most reusable “base” events for understanding later metrics are the clock events, branch retired/mispredict events, `TOPDOWN.SLOTS`, `CYCLE_ACTIVITY.*`, `UOPS_*`, and `INT_MISC.*`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/rkl-metrics.json`
Purpose: Rocket Lake metric library, mostly topdown/TMA formulas plus power, SoC, SMT, memory, branch, FP, TSX, and residency summaries expressed in perf’s metric DSL.

Important symbols/configuration:
- Core top-level TMA metrics: `tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, `tma_retiring`.
- Large hierarchy of derived bottlenecks: fetch, branch mispredicts, memory bandwidth/latency/TLB/synchronization, compute bound, microcode, ports, FP, branch mix, cache MPKI/bandwidth, OS/kernel, power, SMT, TSX.
- DSL features visible here: escaped event names (`topdown\\-fe\\-bound`), inline conditionals (`if #SMT_on else`), `has_event(...)`, `max/min`, threshold expressions, and `MetricConstraint: NO_GROUP_EVENTS`.
- Grouping metadata is substantial: `MetricGroup`, `DefaultMetricgroupName`, `MetricgroupNoGroup`, `ScaleUnit`, and thresholds drive presentation as much as formulas do.

Dependencies/integration role:
- Consumes raw events from the Rocket Lake event tables in this subset: `pipeline.json`, `other.json`, `virtual-memory.json`, `uncore-interconnect.json`, and `uncore-other.json`.
- This is the integration point where low-level PMU names become user-facing perf metrics; it effectively defines the Rocket Lake analysis vocabulary.

Risks:
- Many formulas assume availability of referenced events and helper metrics; missing events or unsupported uncore blocks can break groups or force multiplexing.
- Some expressions divide by sparse events without explicit guards, so low-count or zero-count cases depend on perf’s evaluator behavior.
- `NO_GROUP_EVENTS` marks formulas that are especially sensitive to grouping; collection accuracy can differ from simpler ratios.
- A few metrics depend on names not present in the shown subset, so local validation requires the rest of the Rocket Lake PMU catalog.

Study notes:
- The file is best read in layers: top-level TMA first, then level-2/3 decompositions, then info/diagnostic metrics.
- The explicit cross-links in `PublicDescription` are useful breadcrumbs for reconstructing the intended analysis tree.
- Power-license metrics tie directly back to `CORE_POWER.*`; memory synchronization and bandwidth metrics tie directly to OCR/uncore events.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/uncore-interconnect.json`
Purpose: package-scoped uncore arbitration/interconnect event table for Rocket Lake, focused on ARB tracker requests and occupancy.

Important symbols/configuration:
- Request counters: `UNC_ARB_TRK_REQUESTS.ALL`, `UNC_ARB_TRK_REQUESTS.RD`, `UNC_ARB_COH_TRK_REQUESTS.ALL`.
- Occupancy counters: `UNC_ARB_TRK_OCCUPANCY.ALL`, `UNC_ARB_TRK_OCCUPANCY.RD`, `UNC_ARB_REQ_TRK_OCCUPANCY.DRD`, `UNC_ARB_DAT_OCCUPANCY.ALL`, `UNC_ARB_DAT_OCCUPANCY.RD`.
- All entries are `PerPkg: 1` and `Unit: "ARB"`, so they are uncore/package rather than per-core PMU events.
- Several entries are flagged `Experimental: 1`, indicating weaker stability/validation expectations.

Dependencies/integration role:
- `rkl-metrics.json` uses these events for DRAM bandwidth, memory parallelism, and external-memory latency estimates such as `tma_info_system_dram_bw_use`, `tma_info_system_mem_parallel_reads`, and `tma_info_system_mem_read_latency`.
- These events extend core PMU analysis with package-level traffic/occupancy visibility.

Risks:
- Counter availability is narrow (`Counter 0` or `1` only), so simultaneous uncore measurements are constrained.
- Occupancy-style events are cycle-accumulated quantities, not simple request counts; ratios must pair numerator/denominator carefully.
- `Experimental` flags suggest consumers should expect model-specific quirks or weaker guarantees than architectural core events.

Study notes:
- `REQUESTS.*` and `OCCUPANCY.*` are complementary: one approximates volume, the other time-in-flight.
- The `RD` subset matters because several latency/bandwidth metrics explicitly isolate read traffic.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/uncore-other.json`
Purpose: minimal uncore table defining the socket clock event.

Important symbols/configuration:
- Single fixed event: `UNC_CLOCK.SOCKET`, `Counter: FIXED`, `EventCode: 0xff`, `PerPkg: 1`, `Unit: "CLOCK"`.

Dependencies/integration role:
- `rkl-metrics.json` uses it as `tma_info_system_socket_clks` and from there derives `UNCORE_FREQ`.
- This is a foundational timing denominator for package-level frequency-style metrics.

Risks:
- Because it is package-scoped and fixed, it should not be mixed mentally with per-thread core clocks.
- Any metric built on it inherits whatever sampling/scheduling support perf has for this specific uncore block.

Study notes:
- This file is tiny but important: it provides the only visible direct uncore clock source in the subset.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/virtual-memory.json`
Purpose: Rocket Lake PMU definitions for TLB miss, STLB hit, page-walk, page-size, and flush behavior across data loads, data stores, and instruction fetch.

Important symbols/configuration:
- Load-side families: `DTLB_LOAD_MISSES.STLB_HIT`, `WALK_ACTIVE`, `WALK_COMPLETED*`, `WALK_PENDING`.
- Store-side families mirror loads via `DTLB_STORE_MISSES.*`.
- Instruction-side families: `ITLB_MISSES.STLB_HIT`, `WALK_ACTIVE`, `WALK_COMPLETED*`, `WALK_PENDING`.
- Flush events: `TLB_FLUSH.DTLB_THREAD`, `TLB_FLUSH.STLB_ANY`.
- Page-size decomposition is explicit for load/store walks (`1G`, `2M_4M`, `4K`); ITLB only shows `2M_4M` and `4K` in this subset.

Dependencies/integration role:
- `rkl-metrics.json` consumes these directly for TLB-bound and page-walk decomposition metrics such as `tma_dtlb_load`, `tma_dtlb_store`, `tma_load_stlb_miss_*`, `tma_store_stlb_miss_*`, `tma_itlb_misses`, `tma_code_stlb_miss_*`.
- These events are the raw source for separating cache/memory stalls from address-translation stalls in topdown analysis.

Risks:
- `WALK_ACTIVE`/`WALK_PENDING` are cycle or occupancy style signals, while `WALK_COMPLETED*` are completed-walk counts; formulas must not treat them interchangeably.
- Like other core events here, most are limited to counters `0-3`, which can restrict metric grouping.
- TLB flush events are attempt counters; they do not directly measure latency cost.

Study notes:
- The consistent triplet of `STLB_HIT`, `WALK_ACTIVE/PENDING`, and `WALK_COMPLETED_*` makes this file straightforward to map onto latency vs miss-source metrics.
- The split by access type and page size is what enables the deeper `tma_*_stlb_miss_{4k,2m,1g}` breakdowns.
