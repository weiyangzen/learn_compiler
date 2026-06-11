## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/bdw-metrics.json`
- Purpose: declarative derived-metric catalog for Broadwell `perf`, spanning power/SoC summary metrics and a large Topdown/TMA hierarchy (`TopdownL1` through `TopdownL6`).
- Important schema fields are `MetricName`, `MetricExpr`, `MetricGroup`, `MetricThreshold`, `MetricConstraint`, `ScaleUnit`, and occasional `MetricgroupNoGroup`/`PublicDescription`. The file is expression-heavy rather than event-definition-heavy.
- Important symbols/configuration:
  - Base counter/event references such as `L1D.REPLACEMENT`, `L2_RQSTS.*`, `MEM_LOAD_UOPS_*`, `OFFCORE_REQUESTS_*`, `BACLEARS.ANY`, `IDQ.*`, `FP_ARITH_INST_RETIRED.*`.
  - Pseudo-events and runtime variables such as `msr@tsc@`, `msr@aperf@`, `msr@smi@`, `power@energy-pkg@`, `duration_time`, `#SMT_on`, `#num_dies`, `#num_cpus_online`, `#core_wide`.
  - Derived metrics depend on each other extensively, e.g. `tma_backend_bound`, `tma_memory_bound`, `tma_fetch_latency`, `tma_fp_arith`.
- Dependencies visible in this subset:
  - Frontend metrics consume events from `frontend.json`.
  - Cache/memory metrics consume events from `cache.json`.
  - FP metrics consume `FP_ARITH_INST_RETIRED.*` from `floating-point.json`.
  - Many referenced events/symbols are not defined in the provided subset, so this file is only one layer of a larger metric graph.
- Integration role: this is the user-facing semantic layer. The lower JSONs define raw events; this file turns them into normalized percentages, rates, and heuristics that `perf` can present and threshold.
- Risks:
  - Heavy cross-metric dependency means missing or renamed base events can break many formulas.
  - `NO_GROUP_EVENTS` and `NO_GROUP_EVENTS_SMT` constraints are operationally important; ignoring them would distort results.
  - Some formulas intentionally approximate or overlap, and several descriptions warn about overcounting or heuristic behavior.
  - Expressions mix raw counts, per-core/per-thread clocks, and socket-level counters; scope mismatches are easy to introduce.
- Study notes: read this as a layered DAG. Start with `tma_frontend_bound`, `tma_bad_speculation`, `tma_retiring`, `tma_backend_bound`, then descend into `fetch_*`, `memory_*`, `ports_*`, and FP subtrees.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/cache.json`
- Purpose: raw memory/cache/offcore PMU event definitions for Broadwell, including core cache hierarchy events, PEBS-capable memory-source events, and the large `OFFCORE_RESPONSE` programming matrix.
- Important schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, plus optional `CounterMask`, `AnyThread`, `PEBS`, `Data_LA`, `Errata`, `MSRIndex`, and `MSRValue`.
- Important symbols/configuration:
  - Core hierarchy events: `L1D.REPLACEMENT`, `L1D_PEND_MISS.*`, `L2_RQSTS.*`, `L2_LINES_*`, `LONGEST_LAT_CACHE.*`.
  - Retired memory-source events: `MEM_LOAD_UOPS_RETIRED.*`, `MEM_LOAD_UOPS_L3_HIT_RETIRED.*`, `MEM_LOAD_UOPS_L3_MISS_RETIRED.LOCAL_DRAM`, `MEM_UOPS_RETIRED.*`.
  - Offcore queue/latency events: `OFFCORE_REQUESTS.*`, `OFFCORE_REQUESTS_OUTSTANDING.*`, `OFFCORE_REQUESTS_BUFFER.SQ_FULL`.
  - MSR-programmed filters: `OFFCORE_RESPONSE.*` use paired event codes `0xB7, 0xBB` with explicit `MSRIndex`/`MSRValue`.
- Dependencies/integration:
  - This file is a direct input to `bdw-metrics.json`; many memory and coherence metrics use these event names verbatim.
  - `OFFCORE_RESPONSE` entries are binary-tooling relevant because they encode extra match criteria in dedicated MSRs, not just normal event select fields.
- Risks:
  - Broadwell errata are explicitly attached to several events (`BDM100`, `BDE70`, `BDM76`, `BDM35`), so consumers must treat these as architecture-qualified, not universally trustworthy counters.
  - The `OFFCORE_RESPONSE` matrix is highly repetitive; schema or copy/paste mistakes would be hard to spot.
  - Scope differs across entries: some are per-thread, some `AnyThread`, some PEBS/data-source qualified, some queue occupancy over cycles.
  - Similar names with different semantics (`REQUESTS`, `OUTSTANDING`, `RETIRED`, `RESPONSE`) can be confused in metric formulas.
- Study notes: separate the file into three buckets when reading: cache hierarchy traffic, retired load/store source attribution, and offcore/MSR-filtered response classification.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/counter.json`
- Purpose: declares available fixed and generic counter counts per PMU unit for Broadwell-related units.
- Important symbols/configuration:
  - `core`: `CountersNumFixed=3`, `CountersNumGeneric=4`.
  - `CBOX`: `0` fixed, `2` generic.
  - `ARB`: `0` fixed, `2` generic.
  - `cbox_0`: `1` fixed, `0` generic.
- Integration role: this is capacity metadata for event scheduling/grouping rather than an event catalog; it constrains how many events can be collected simultaneously on each unit.
- Dependencies: higher-level event/metric scheduling must align event unit choice with these counts. This directly matters for metric constraints like grouped vs non-grouped collection.
- Risks:
  - Mixed numeric typing is visible: some counts are strings, one entry uses integer `1`. Any strict schema consumer needs normalization.
  - Unit naming mixes aggregate-style (`CBOX`) and instance-style (`cbox_0`) identifiers; matching logic must distinguish them correctly.
- Study notes: this file is small but operationally important. It explains why some metrics need multiplexing or no-group constraints even when formulas look simple.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/floating-point.json`
- Purpose: raw floating-point and SIMD-related event definitions for Broadwell, centered on retired FP arithmetic classes, FP assists, move elimination, AVX/SSE transition assists, and SIMD PRF dispatch cancellations.
- Important symbols/configuration:
  - Main arithmetic family: `FP_ARITH_INST_RETIRED.*` for scalar, vector, width-specific, precision-specific, and aggregate subevents.
  - Assist family: `FP_ASSIST.*` for SIMD/x87 input/output assist cases.
  - Misc behavior events: `MOVE_ELIMINATION.SIMD_*`, `OTHER_ASSISTS.AVX_TO_SSE`, `OTHER_ASSISTS.SSE_TO_AVX`, `UOP_DISPATCHES_CANCELLED.SIMD_PRF`.
- Dependencies/integration:
  - `bdw-metrics.json` directly consumes `FP_ARITH_INST_RETIRED.SCALAR`, `.VECTOR`, `.128B_PACKED_*`, `.256B_PACKED_*`, and scalar precision events for TMA FP metrics and flop rates.
  - The metrics file also references some assist-related symbols not present in this subset, so this file is only part of the FP event surface.
- Risks:
  - Descriptions repeatedly note intentional double-counting for DPP/FMA-style instructions, so these are not simple instruction counters.
  - Several public descriptions require DAZ/FTZ MXCSR settings for correct use; results are configuration-sensitive.
  - `OTHER_ASSISTS.*` transition events carry `BDM30` errata.
- Study notes: treat these events as semantic FP workload classifiers, not just performance counters. Width and scalar/vector splits are especially important because the metric layer converts them into utilization and GFLOPS estimates.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/frontend.json`
- Purpose: raw frontend/decode-path PMU definitions for Broadwell, covering branch resteers, icache stalls, DSB/MITE/MS delivery behavior, and uop under-delivery to RAT.
- Important symbols/configuration:
  - Branch/frontend disruption: `BACLEARS.ANY`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `ICACHE.IFDATA_STALL`, `ICACHE.MISSES`.
  - Delivery-path accounting: `IDQ.ALL_DSB_*`, `IDQ.ALL_MITE_*`, `IDQ.DSB_*`, `IDQ.MITE_*`, `IDQ.MS_*`, `IDQ.EMPTY`.
  - Frontend shortfall: `IDQ_UOPS_NOT_DELIVERED.*`, including `CYCLES_0_UOPS_DELIV.CORE`.
  - Several entries refine the same base event with `CounterMask`, `EdgeDetect`, or `Invert`.
- Dependencies/integration:
  - `bdw-metrics.json` uses these events heavily for `tma_frontend_bound`, `tma_fetch_latency`, `tma_fetch_bandwidth`, `tma_dsb`, `tma_mite`, `tma_dsb_switches`, `tma_ms_switches`, `tma_icache_misses`, and branch-resteer metrics.
- Risks:
  - Semantics are subtle: many counters measure cycles, not events, and some measure “not delivered” slots only when RAT/backend conditions hold.
  - The same event code/umask pair can represent distinct derived counters depending on `CounterMask`, `Invert`, or `EdgeDetect`; consumers must preserve those modifiers exactly.
  - DSB/MITE/MS distinctions are path-sensitive and easy to misread if only the `EventName` prefix is considered.
- Study notes: map this file onto the Broadwell frontend pipeline: branch prediction/resteer, icache supply, DSB vs MITE delivery, microcode sequencer involvement, then RAT-facing under-delivery. That ordering lines up with the derived metrics.
