## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/skl-metrics.json`
- Purpose: declarative Skylake metric catalog for `perf`, mostly Topdown Microarchitecture Analysis (`tma_*`) plus power, SMT, cache/TLB, memory, branch, TSX, and system summary metrics.
- Important fields: `MetricName` is the public metric id; `MetricExpr` is the expression language payload; `MetricGroup` organizes UI/grouping; `MetricThreshold` marks heuristics; `MetricConstraint` gates unsupported event groupings; `ScaleUnit` controls presentation. `MetricgroupNoGroup` appears on some Topdown nodes to keep hierarchy identity even when grouping is constrained.
- Key visible symbols/configuration: heavy reuse of derived `tma_*` nodes builds a dependency graph inside the same file; expressions also reference raw PMU events, pseudo-events (`duration_time`), MSR-backed events (`msr@tsc@`, `msr@aperf@`, `msr@smi@`), power events (`power@energy-pkg@`), C-state events, and perf expression variables such as `#SMT_on`, `#core_wide`, `#num_dies`, `#num_cpus_online`.
- Integration role: this is the high-level semantic layer over the raw event JSON files. Metrics like `tma_info_system_dram_bw_use`, `tma_info_system_socket_clks`, `tma_dtlb_load`, `tma_l3_hit_latency`, `tma_mem_bandwidth`, and `tma_branch_mispredicts` clearly depend on named events exported elsewhere in the Skylake PMU tables.
- Dependency patterns: the file mixes base ratios (`tma_frontend_bound`, `tma_backend_bound`, `tma_retiring`) with progressively derived bottleneck estimators (`tma_bottleneck_*`) and detail splits (`tma_load_stlb_miss_4k`, `tma_port_0`, `tma_fp_vector_256b`). Many formulas use `min/max/if/has_event` guards, but not all divisors are guarded.
- Risks: expression correctness is fragile because many formulas are long, nested, and cross-reference other metrics. There are visible data-quality anomalies in the prompt: a truncated `BriefDescription` for `tma_bottleneck_irregular_overhead`, a suspicious denominator fragment `tma_store_latency - tma_store_latency`, and at least one odd `BriefDescription` value (`tma_info_pipeline_execute`). These are the kinds of issues that can silently skew derived output.
- Study notes: start from Topdown L1 (`tma_frontend_bound`, `tma_bad_speculation`, `tma_backend_bound`, `tma_retiring`), then trace one subtree at a time. Keep separate mental buckets for raw events, helper metrics (`tma_info_*`), and user-facing bottleneck summaries. Treat aggregate FP and memory metrics carefully because several explicitly allow overlap or overcounting.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/uncore-cache.json`
- Purpose: raw uncore CBOX/LLC event definitions for Skylake package-level cache lookup and cross-snoop behavior.
- Important fields: `EventName`, `EventCode`, `UMask`, `Unit`, `Counter`, and `PerPkg`. `PerPkg: "1"` marks these as package-scoped rather than per-core.
- Key symbols/configuration: `UNC_CBO_CACHE_LOOKUP.*` splits LLC lookups by request type (`ANY/READ/WRITE`) and MESI result (`ES/I/M/MESI`). `UNC_CBO_XSNP_RESPONSE.*` exposes cross-core snoop outcomes. `UNC_CLOCK.SOCKET` is a fixed uncore clock source on `cbox_0`.
- Dependencies: metrics that normalize uncore activity by socket clocks or derive socket frequency need `UNC_CLOCK.SOCKET`; coherence and LLC-hit characterization metrics can build on the cache lookup and snoop-response names exported here.
- Integration role: this file is the uncore cache/coherency substrate for higher-level uncore frequency, LLC residency/lookup, and snoop-related analyses in the Skylake perf event database.
- Risks: only counters `0,1` are available for most CBOX events, so concurrent collection is narrow and likely to multiplex. Package scope also means consumers must normalize correctly across dies/cores instead of treating counts as thread-local.
- Study notes: read the `UMask` values as pre-encoded semantic filters over a shared event code. `READ_MESI`/`WRITE_MESI` are aggregate states; `*_ES`, `*_I`, `*_M` are narrower probes useful for sanity-checking coherence behavior.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/uncore-interconnect.json`
- Purpose: raw ARB interconnect / memory-controller tracker events for Skylake uncore request traffic and occupancy.
- Important fields: `Unit: "ARB"` selects the PMU block; `CounterMask` is used for cycle-presence style events; `PerPkg: "1"` makes all of these package-scoped.
- Key symbols/configuration: `UNC_ARB_TRK_REQUESTS.*` counts request allocations; `UNC_ARB_COH_TRK_REQUESTS.ALL` isolates coherent tracker allocations; `UNC_ARB_TRK_OCCUPANCY.*` measures outstanding intervals rather than completed transactions; `DATA_READ` and `DRD_DIRECT` share the same encoding, so one is effectively an alias.
- Dependencies: bandwidth and latency helpers in the metric file visibly rely on `UNC_ARB_TRK_REQUESTS.*`, `UNC_ARB_COH_TRK_REQUESTS.ALL`, and occupancy signals for normalization and parallelism estimates.
- Integration role: these events bridge core-visible LLC misses/offcore requests to package-level memory-controller pressure, enabling DRAM bandwidth, occupancy, and latency-style derived metrics.
- Risks: occupancy counters are not simple event counts; they represent per-cycle outstanding depth and need careful denominator choice. Counter availability is asymmetric (`Counter: "0"` for occupancy, `0,1` for requests), so naïve grouping can fail or multiplex.
- Study notes: distinguish “request count” from “occupancy sum” and from “cycles with at least one outstanding request.” Those three support throughput, average depth, and duty-cycle calculations respectively.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/virtual-memory.json`
- Purpose: Skylake TLB/page-walk event table covering DTLB load/store misses, ITLB misses, EPT walks, and flush activity.
- Important fields: standard PMU encoding (`EventCode`, `UMask`, `Counter`) plus `CounterMask` for “cycles with at least one PMH busy” variants and `SampleAfterValue` defaults for sampling.
- Key symbols/configuration: the file consistently splits demand load/store/code translation misses into `MISS_CAUSES_A_WALK`, `STLB_HIT`, `WALK_ACTIVE`, `WALK_COMPLETED`, page-size-specific `WALK_COMPLETED_*`, and `WALK_PENDING`. It also adds `EPT.WALK_PENDING`, `ITLB.ITLB_FLUSH`, and `TLB_FLUSH.*`.
- Dependencies: many visible `skl-metrics.json` expressions directly consume these names, especially `DTLB_*`, `ITLB_MISSES.*`, and `EPT.WALK_PENDING`, to estimate TLB pressure, page walk utilization, and page-size mix.
- Integration role: this file is the raw translation subsystem feed for higher-level Topdown memory/TLB metrics and any perf report that wants page-walk cost rather than generic cache stall cost.
- Risks: `WALK_ACTIVE` and `WALK_PENDING` are different count domains; the former can be thresholded by `CounterMask`, while the latter is a per-PMH occupancy-style accumulation. The descriptions explicitly exclude EPT duration from several Skylake walk events, so virtualized workloads need the separate `EPT.WALK_PENDING` signal.
- Study notes: load, store, and code paths are modeled symmetrically enough to compare them directly. Page-size-specific completed-walk events are the easiest entry point for studying huge-page effectiveness.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/cache.json`
- Purpose: large Skylake-X core/cache/offcore event catalog spanning L1D, L2, LLC, retired memory ops, prefetches, snoop responses, offcore queue occupancy, and MSR-programmed `OFFCORE_RESPONSE` filters.
- Important fields: core PMU encoding via `EventCode`/`UMask`; `PEBS` and `Data_LA` on retired memory events; `AnyThread` for shared-core accounting; `Errata` on `LONGEST_LAT_CACHE.*`; `Deprecated` on old aliases; `MSRIndex`/`MSRValue` for `OFFCORE_RESPONSE.*` filter programming.
- Key symbols/configuration: 
  - Cache hierarchy: `L1D_*`, `L2_LINES_*`, `L2_RQSTS.*`, `LONGEST_LAT_CACHE.*`.
  - Retired memory access sources: `MEM_INST_RETIRED.*`, `MEM_LOAD_RETIRED.*`, `MEM_LOAD_L3_HIT_RETIRED.*`, `MEM_LOAD_L3_MISS_RETIRED.*`.
  - Uncore queue pressure: `OFFCORE_REQUESTS.*`, `OFFCORE_REQUESTS_BUFFER.SQ_FULL`, `OFFCORE_REQUESTS_OUTSTANDING.*`.
  - Filtered responses: a very large `OFFCORE_RESPONSE.<request>.<location>.<snoop>` matrix encoded by MSR values.
- Dependencies: this file exports many names used by topdown-style metrics and any cache/memory analysis on Skylake-X. `counter.json` bounds how many of these can be collected concurrently on `core` and uncore units.
- Integration role: it is the main raw-data layer for SKX memory hierarchy analysis. The presence of detailed offcore response filters lets perf separate L3 hits, forwarded snoops, no-snoop-needed hits, remote DRAM, and related sources without hardcoding them elsewhere.
- Risks: several events overlap conceptually, so summing them can double-count. The `OFFCORE_RESPONSE` family is especially fragile because correct measurement depends on pairing the right event select with the correct MSR filter. `LONGEST_LAT_CACHE.*` carries visible errata `SKL057`, and `L2_LINES_OUT.USELESS_PREF` is explicitly deprecated.
- Study notes: treat the file as three layers: plain counts (`OFFCORE_REQUESTS.*`), occupancy sums / cycle-qualified occupancy (`OFFCORE_REQUESTS_OUTSTANDING.*`), and response classification (`OFFCORE_RESPONSE.*`). That separation is essential for deriving bandwidth, latency, and source attribution correctly.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/counter.json`
- Purpose: declares counter inventory per PMU unit for Skylake-X, not event semantics.
- Important fields: `Unit`, `CountersNumFixed`, `CountersNumGeneric`.
- Key symbols/configuration: `core` has `3` fixed and `4` generic counters; uncore blocks such as `CHA`, `IIO`, `UPI`, `M2M`, `PCU` mostly have only generic counters; `iMC` and `UBOX` expose a single fixed counter; `IRP` is notably narrow with only `2` generics.
- Dependencies: event grouping/scheduling logic must consult this table to decide whether a requested set is directly countable or requires multiplexing.
- Integration role: this is capacity metadata for the rest of the PMU JSON inventory. It matters for `perf stat` correctness, constraint solving, and user expectations around simultaneous collection.
- Risks: small generic-counter counts on several units make broad event groups expensive or inaccurate under multiplexing. Unit names must match the PMU unit names used by the corresponding event files.
- Study notes: keep this file beside the raw event tables when reasoning about feasibility. Many “why can’t I count these together?” questions reduce to this inventory.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/floating-point.json`
- Purpose: Skylake-X floating-point retired-instruction and FP-assist event definitions, with precision and vector-width breakdowns.
- Important fields: `EventName`, `EventCode`, `UMask`, `PublicDescription`, and `SampleAfterValue`. `FP_ASSIST.ANY` also uses `CounterMask` semantics because it counts cycles with assists.
- Key symbols/configuration: `FP_ARITH_INST_RETIRED.*` is split by scalar/vector and by width (`128B`, `256B`, `512B`) and precision (`SINGLE`, `DOUBLE`), plus mixed aggregate buckets like `4_FLOPS`, `8_FLOPS`, `SCALAR`, and `VECTOR`.
- Dependencies: these events are the raw basis for FLOP rates, FP mix, vector-width mix, and assist-related bottleneck metrics. Several descriptions explicitly state DAZ/FTZ in `MXCSR` must be set for intended behavior.
- Integration role: this file provides the architectural FP accounting layer that higher-level metrics can use without embedding width/precision math themselves.
- Risks: many counters intentionally count operations, not instructions, and some count twice for DPP and FM(N)ADD/SUB. Aggregates like `VECTOR`, `4_FLOPS`, and `8_FLOPS` overlap with width-specific leaves, so they are not safe to sum blindly. `FP_ASSIST.ANY` is cycle-based, not retired-op based.
- Study notes: use width-specific events for exact mix studies and aggregate events for quick throughput estimates. Always normalize with the double-counting rules in mind, especially when comparing scalar versus vectorized code paths.
