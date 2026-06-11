## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/cache.json`
- Purpose: Westmere-EX core PMU event table for cache hierarchy, load/store retirement, offcore traffic, queueing, and latency-oriented memory analysis. This is declarative input for `perf` PMU-events generation, not executable code.
- Important fields/config: most records use `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`. Specialized records add `PEBS`, `MSRIndex`, `MSRValue`, `CounterMask`, `EdgeDetect`, and `Invert`, which means the schema supports precise sampling, MSR-programmed filters, and occupancy/cycle-style derived encodings.
- Important event families: `L1D_*`, `L1I.*`, `L2_*`, `LONGEST_LAT_CACHE.*`, `MEM_INST_RETIRED.*LATENCY_ABOVE_THRESHOLD_*`, `MEM_LOAD_RETIRED.*`, `MEM_UNCORE_RETIRED.*`, `OFFCORE_REQUESTS*`, `OFFCORE_RESPONSE.*`, `SQ_MISC.*`, `STORE_BLOCKS.*`. The `MEM_INST_RETIRED.LATENCY_ABOVE_THRESHOLD_*` series is notable because it binds latency thresholds through `MSRIndex: 0x3F6`.
- Dependencies/integration role: tightly coupled to Intel Westmere-EX PMU encodings and to perf’s JSON loader. `OFFCORE_RESPONSE.*` entries depend on programming `MSR 0x1A6`; PEBS-tagged events depend on precise-event support; counter restrictions like `Counter: "2"` or `"3"` constrain schedulability against the hardware PMU.
- Risks: this file is heavily repetitive and manually encoded, so wrong `MSRValue`, `UMask`, or counter affinity would silently mismeasure. There is visible overlap in subject matter with `memory.json`; the distinction appears organizational rather than structural, so consumers must avoid assuming categories are mutually exclusive.
- Study notes: focus first on the pattern language. `OFFCORE_RESPONSE.<request class>.<response class>` names correspond to a request-mask plus response-mask packed into `MSRValue`; occupancy-style events often pair a raw count with a `_NOT_EMPTY` variant using `CounterMask: "1"`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/counter.json`
- Purpose: minimal capability descriptor for the Westmere-EX PMU.
- Important symbols/config: `Unit: "core"`, `CountersNumFixed: "4"`, `CountersNumGeneric: "4"`.
- Dependencies/integration role: this metadata informs perf tooling how many fixed and programmable counters exist for this PMU model, which matters when validating event placement and multiplexing.
- Risks: correctness is foundational; if these counts are wrong, scheduler decisions for fixed events like `INST_RETIRED.ANY` or `CPU_CLK_UNHALTED.*` become invalid.
- Study notes: treat this as machine-description metadata that complements the event JSON files rather than an event catalog itself.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/floating-point.json`
- Purpose: Westmere-EX floating-point, MMX, SSE, and SIMD-integer event definitions.
- Important symbols/config: `FP_ASSIST.*` tracks x87 assists and is PEBS-capable; `FP_COMP_OPS_EXE.*` classifies executed computational FP/MMX/SSE uops; `FP_MMX_TRANS.*` measures domain transitions; `SIMD_INT_128.*` and `SIMD_INT_64.*` split integer SIMD activity by operation class such as `PACKED_ARITH`, `PACKED_MPY`, and `SHUFFLE_MOVE`.
- Dependencies/integration role: consumed by perf to expose instruction-mix and numeric-pipeline counters for this microarchitecture. All events target generic counters `0-3`.
- Risks: names describe uops/operation classes, not necessarily architected instructions, so derived “instruction mix” conclusions can be misleading. Only the assist family is marked PEBS here, so precision expectations differ across seemingly related events.
- Study notes: this file is useful for differentiating x87/MMX/SSE execution domains and for spotting expensive legacy transitions (`FP_MMX_TRANS`) that can indicate old codegen or ABI boundary issues.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/frontend.json`
- Purpose: small front-end decode catalog focused on macro-instruction decoding behavior.
- Important symbols/config: `MACRO_INSTS.DECODED`, `MACRO_INSTS.FUSIONS_DECODED`, and `TWO_UOP_INSTS_DECODED`, all programmable on counters `0-3`.
- Dependencies/integration role: complements the broader pipeline file with a narrow decode-oriented view. These events help analyze front-end efficiency and instruction fusion rates.
- Risks: the file is intentionally sparse, so anyone studying front-end bottlenecks must combine it with `pipeline.json` events like `ILD_STALL.*`, `INST_DECODED.DEC0`, and `UOPS_DECODED.*`.
- Study notes: the main value here is the contrast between raw decode volume and fusion behavior; it is a good starting point for fusion-sensitive workloads.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/memory.json`
- Purpose: memory-focused Westmere-EX event subset, centered on misalignment plus DRAM/LLC-miss filtered offcore responses.
- Important symbols/config: one local core event `MISALIGN_MEM_REF.STORE`, then a large `OFFCORE_RESPONSE.*` matrix using `EventCode: 0xB7`, `MSRIndex: 0x1A6`, and `MSRValue` encodings for `ANY_DRAM`, `ANY_LLC_MISS`, `LOCAL_DRAM`, and `REMOTE_DRAM` across request classes such as `ANY_DATA`, `DEMAND_DATA_RD`, `PF_IFETCH`, and `PREFETCH`.
- Dependencies/integration role: depends on the same offcore-response filter mechanism seen in `cache.json`, but organized specifically around memory locality and LLC-miss interpretation. These definitions are likely intended for higher-level memory-latency and NUMA locality analysis.
- Risks: counter restriction is consistently `Counter: "2"` for offcore-response events, so combinations are limited. The dense `MSRValue` matrix is error-prone, and overlap with cache/offcore entries in `cache.json` means category boundaries are editorial, not hardware-enforced.
- Study notes: this file is best read as a filtered projection of the general offcore-response space: request class on one axis, response locality on the other.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/other.json`
- Purpose: miscellaneous PMU catalog for segment rename behavior, load-dispatch quirks, store-buffer drain, snoop queue activity, and super-queue stalls.
- Important symbols/config: `LOAD_BLOCK.OVERLAP_STORE`, `LOAD_DISPATCH.*`, `PARTIAL_ADDRESS_ALIAS`, `SB_DRAIN.ANY`, `SNOOPQ_REQUESTS*`, `SNOOP_RESPONSE.*`, and `SQ_FULL_STALL_CYCLES`. Outstanding snoop-queue events on counter `0` use paired count and `_NOT_EMPTY` cycle forms via `CounterMask: "1"`.
- Dependencies/integration role: fills gaps not covered by cache/pipeline/floating-point categories, especially coherence traffic and memory-ordering side effects visible at the core PMU level.
- Risks: several events are microarchitecturally specific and easy to overinterpret without pairing them with cache/offcore counters. Counter-0-only outstanding metrics can conflict with other occupancy-style events.
- Study notes: this is a good file for investigating overlap/aliasing pathologies and coherence pressure, especially when offcore metrics suggest remote traffic.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/pipeline.json`
- Purpose: the main execution-pipeline and control-flow event catalog for Westmere-EX, covering arithmetic units, branch prediction, fixed counters, decode/issue/execute/retire flow, machine clears, stalls, and port usage.
- Important symbols/config: branch families (`BR_INST_EXEC.*`, `BR_MISP_EXEC.*`, `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`), clock families (`CPU_CLK_UNHALTED.*` including fixed counters), front-end pressure (`ILD_STALL.*`, `INST_DECODED.DEC0`, `LSD.*`, `UOPS_DECODED.*`), back-end pressure (`RESOURCE_STALLS.*`, `RAT_STALLS.*`, `MACHINE_CLEARS.*`), and throughput/port families (`UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, `UOPS_RETIRED.*`). Several events use `AnyThread`, `CounterMask`, `Invert`, and `EdgeDetect` to express occupancy or stall-cycle semantics.
- Dependencies/integration role: this is the broadest performance-analysis source in the subset. It integrates fixed-counter naming with programmable equivalents and exposes PEBS-capable retired-event families for precise attribution.
- Risks: semantic subtlety is high. Many events are not simple counts but conditional encodings of cycles or transitions. There is at least one visible naming/description mismatch: `BR_MISP_EXEC.DIRECT_NEAR_CALL` is described as “Mispredicted non call branches executed,” which suggests either a copy/paste error or source-document inconsistency.
- Study notes: start by grouping events by pipeline stage rather than file order. The fixed/programmed duals (`INST_RETIRED.ANY` vs `ANY_P`, `CPU_CLK_UNHALTED.THREAD` vs `THREAD_P`) are especially useful for understanding how perf maps architectural concepts onto different counter types.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/virtual-memory.json`
- Purpose: TLB and page-walk event catalog for Westmere-EX, plus a few PEBS retirement events for TLB-missing loads/stores.
- Important symbols/config: `DTLB_LOAD_MISSES.*`, `DTLB_MISSES.*`, `ITLB_MISSES.*`, `ITLB_FLUSH`, `LARGE_ITLB.HIT`, `EPT.WALK_CYCLES`, `ITLB_MISS_RETIRED`, `MEM_LOAD_RETIRED.DTLB_MISS`, and `MEM_STORE_RETIRED.DTLB_MISS`. The file distinguishes walk completion, walk cycles, STLB hits, and large-page behavior.
- Dependencies/integration role: complements cache/memory data with translation-side latency and virtualization overhead (`EPT.WALK_CYCLES`).
- Risks: `DTLB_LOAD_MISSES.*` and `DTLB_MISSES.*` are similar but not identical families; the `PDE_MISS` description explicitly notes 2M-page counting behavior, so naïve comparisons can be wrong. Retired PEBS events and speculative miss events measure different phases of execution.
- Study notes: use this file to separate translation bottlenecks from cache bottlenecks. Large-page and EPT-specific counters are the main architecture-specific signals.

## `sources/bpf-next/tools/perf/pmu-events/arm64_metrics.py`
- Purpose: Python CLI that generates ARM64 perf metric JSON for a chosen vendor/model subtree.
- Important symbols/config: `main()`, nested `dir_path()` validator, argparse options `-metricgroups`, `vendor`, `model`, `events_path`, and the assembly of `directory = f"{_args.events_path}/arm64/{_args.vendor}/{_args.model}/"`. It imports `LoadEvents`, `MetricGroup`, `JsonEncodeMetric`, `JsonEncodeMetricGroupDescriptions`, and `Cycles`.
- Dependencies/integration role: this is generator-side tooling, not PMU data. It loads event definitions from disk, builds a top-level `MetricGroup("", [Cycles()])`, then prints either full metric JSON or metric-group description JSON depending on `-metricgroups`.
- Risks: there is little defensive handling beyond directory validation; bad vendor/model combinations fail downstream in `LoadEvents`. `_args` is global but only needed inside `main`, so the global state is unnecessary. Path assembly is manual string concatenation rather than `os.path.join`.
- Study notes: current scope is intentionally small. The only metric group emitted is `Cycles()`, so this script is a thin wrapper around shared metric-building helpers.

## `sources/bpf-next/tools/perf/pmu-events/common_metrics.py`
- Purpose: shared metric-definition helpers, currently providing a privilege-level cycle breakdown.
- Important symbols/config: `Cycles()` constructs three filtered `Event` objects, `cpu\\-cycles:kHh`, `cpu\\-cycles:G`, and `cpu\\-cycles:uH`, sums them into `cyc`, and returns a `MetricGroup("lpm_cycles", [...])` with metrics `lpm_cycles_total`, `lpm_cycles_user`, `lpm_cycles_kernel`, and `lpm_cycles_guest`. Ratios use `d_ratio`.
- Dependencies/integration role: depends on the local `metric` DSL types `Event`, `Metric`, and `MetricGroup`, and is imported by `arm64_metrics.py` for JSON emission.
- Risks: correctness hinges on perf event-modifier syntax and the escaped event name string. The guest-cycle interpretation is encoded only by the modifier usage and description text; any misunderstanding there would propagate into generated metrics.
- Study notes: this file shows the abstraction layer above raw PMU events: metrics are expressions over events with names, descriptions, units, and group descriptions, suitable for auto-generation rather than hand-written JSON.
