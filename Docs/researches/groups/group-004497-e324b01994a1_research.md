## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-memory.json`
- Purpose: large uncore iMC event catalog for Ice Lake Xeon memory-controller observability, spanning DRAM command traffic, PMM traffic, queue occupancy, power/throttle states, scoreboard behavior, and 2LM tag checks.
- Important symbols/config: repeated schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, plus qualifiers like `Experimental` and `Deprecated`. Units split mainly between `iMC` and `imc_free_running`; one event uses `Counter: "FIXED"` and another `Counter: "4"` for free-running hardware.
- Dependencies: many entries are compositional families sharing a base event code with different `UMask`s, e.g. `UNC_M_CAS_COUNT.*`, `UNC_M_PRE_COUNT.*`, `UNC_M_PMM_*`, `UNC_M_SB_*`, `UNC_M_TAGCHK.*`. Consumers must also honor nonstandard fields like `Deprecated` and experimental aliases.
- Integration role: this is the main source of perf-visible uncore memory events for this microarchitecture; it also exposes package-wide accounting via `PerPkg: "1"` and encodes PMM/2LM-specific telemetry not present in generic core PMU tables.
- Risks: the file carries many deprecated-to-new-name migrations and several naming/description mismatches that can confuse tooling or analysts, especially in `UNC_M_SB_ACCESSES.*`, `UNC_M_SB_CANARY.*`, and starvation families where old and new names coexist. Some descriptions are truncated or generic, so the `EventName`/bit encoding is often more reliable than prose.
- Study notes: read it by subsystems rather than linearly: DRAM command events, PMM queues, scoreboard/tag-check/2LM events, then power/throttle counters. Pay attention to which metrics are occupancy accumulators versus simple occurrence counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-power.json`
- Purpose: Ice Lake Xeon PCU/uncore power-state event catalog focused on package residency, frequency clipping/limits, transition time, thermals, and phase shedding.
- Important symbols/config: all events use `Unit: "PCU"` with `PerPkg: "1"`, making them package-scoped rather than per-core. `UNC_P_CLOCKTICKS` is the baseline time source; residency and limit counters build on that.
- Dependencies: many events are interpretive only when paired with wall-clock or residency denominators, e.g. `UNC_P_FREQ_TRANS_CYCLES`, `UNC_P_FREQ_MAX_*`, `UNC_P_POWER_STATE_OCCUPANCY.*`, and package C-state residency counters.
- Integration role: complements core PMU events with socket/package power-management state, especially useful for perf metric derivation around throttling, C-state behavior, and uncore power-saving features.
- Risks: nearly every non-clock event is marked `Experimental`, so event stability and naming may be less mature. Several counters describe occupancy or residency rather than transitions, so misuse as raw counts would produce misleading conclusions.
- Study notes: anchor analysis on `UNC_P_CLOCKTICKS`, then compare residency, clipping, and transition counters against it. The `UNC_P_POWER_STATE_OCCUPANCY.CORES_*` family is especially important for relating package behavior to active-core population.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/virtual-memory.json`
- Purpose: core-side TLB/page-walk catalog for Ice Lake Xeon, covering DTLB load/store misses, ITLB misses, walk activity/completion, and TLB flushes.
- Important symbols/config: event families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, and `TLB_FLUSH.*`. Several entries use `CounterMask: "1"` to reinterpret a base event as active-cycle counting rather than raw occurrences.
- Dependencies: the same `EventCode`/`UMask` pair can mean either occupancy-like or occurrence-like behavior depending on `CounterMask`, e.g. `WALK_ACTIVE` versus `WALK_PENDING`. `SampleAfterValue` is consistently present, suggesting these are intended to be sample-friendly defaults.
- Integration role: feeds perf’s virtual-memory/TLB analysis for core execution and is a direct dependency surface for higher-level metrics that estimate TLB cost.
- Risks: visible definitions include `WALK_ACTIVE`, `WALK_COMPLETED`, and `WALK_PENDING`, but not `WALK_DURATION`; if another metric file references `WALK_DURATION`, that dependency is not satisfied within this prompt subset. Analysts also need to distinguish STLB-hit events from true hardware page walks.
- Study notes: group by access type first: load, store, instruction. The most decision-useful split is usually STLB hit versus full walk, then by page size for completed walks.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/cache.json`
- Purpose: Ivy Bridge cache/offcore event catalog for L1D, L2, LLC, SuperQueue/offcore traffic, memory-load retirement source attribution, and offcore-response MSR-programmed filters.
- Important symbols/config: standard event fields appear alongside `AnyThread`, `PEBS`, `MSRIndex`, and `MSRValue`. The `OFFCORE_RESPONSE.*` family is the most ABI-sensitive part because each logical event requires extra MSR programming, not just `EventCode`/`UMask`.
- Dependencies: strong internal dependency between basic cache events (`L1D_*`, `L2_*`, `LONGEST_LAT_CACHE.*`, `MEM_LOAD_UOPS_*`, `OFFCORE_REQUESTS_*`) and later metric formulas. `OFFCORE_RESPONSE.*` filters also depend on the two-event-code encoding `0xB7, 0xBB` plus MSR selectors.
- Integration role: this is the primary Ivy Bridge memory-hierarchy event source used both for direct perf reporting and as operands in derived topdown metrics.
- Risks: semantic differences between “transactions”, “requests”, “hits”, “misses”, and occupancy/cycle forms are easy to collapse incorrectly. Offcore-response filters are especially fragile because a wrong `MSRValue` changes the meaning entirely while leaving the event name looking valid.
- Study notes: split the file into four blocks when studying: L1/L2 structural events, retired-load data-source PEBS events, offcore request/outstanding events, and offcore-response filtered events. The last block is the most important for understanding how perf maps high-level names to model-specific MSR encodings.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/counter.json`
- Purpose: compact counter-capacity description for Ivy Bridge PMU units.
- Important symbols/config: each object declares `Unit`, `CountersNumFixed`, and `CountersNumGeneric` for `core`, `ARB`, and `CBOX`.
- Dependencies: this file is infrastructural rather than analytical; other event tables implicitly rely on these capacities for scheduling/grouping feasibility.
- Integration role: lets tooling know how many programmable versus fixed counters exist per PMU domain, which matters for multiplexing, grouping, and validation.
- Risks: extremely small but important file; any wrong capacity here would skew counter-allocation behavior across many otherwise-correct event definitions.
- Study notes: treat it as platform metadata, not an event catalog. `core` has 3 fixed and 4 generic counters; `ARB` and `CBOX` are far more constrained.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/floating-point.json`
- Purpose: Ivy Bridge floating-point and vector-assist event catalog covering FP assists, FP compute mix, AVX/SSE transition assists, and SIMD move elimination.
- Important symbols/config: core families are `FP_ASSIST.*`, `FP_COMP_OPS_EXE.*`, `OTHER_ASSISTS.*`, `SIMD_FP_256.*`, and `MOVE_ELIMINATION.*`. The file encodes both scalar/vector mix and penalty conditions like AVX-SSE transitions.
- Dependencies: these events are later consumed heavily by `ivb-metrics.json`, especially for `tma_fp_*`, `tma_assists`, `tma_x87_use`, and compute-port utilization reasoning.
- Integration role: provides the raw PMU basis for perf’s FP-flop and heavy-operation analysis on Ivy Bridge.
- Risks: several events count executed or issued uops rather than architectural instructions, so naïve FLOP or instruction-rate interpretation can overcount. `OTHER_ASSISTS.*` events are especially easy to misuse as throughput counters when they are really pathology indicators.
- Study notes: distinguish three layers: assists/pathologies, scalar-vs-packed SSE/x87 execution, and 256-bit AVX execution. That split matches how the later metrics derive “FP arithmetic” versus “assists” versus “vector width” usage.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/frontend.json`
- Purpose: Ivy Bridge frontend delivery/fetch catalog covering BACLEARS, DSB/MITE/MS switching, IDQ delivery modes, instruction-cache behavior, and frontend underdelivery.
- Important symbols/config: `IDQ.*` is the dominant family, with meaning altered by `CounterMask`, `EdgeDetect`, and sometimes the same `UMask` reused for cycles, uops, and occurrences. `DSB2MITE_SWITCHES.*`, `ICACHE.*`, and `IDQ_UOPS_NOT_DELIVERED.*` are key topdown inputs.
- Dependencies: later metrics depend directly on these definitions for fetch-latency, fetch-bandwidth, DSB coverage, microcode-sequencer activity, and branch resteer analysis.
- Integration role: this file is the frontend half of Ivy Bridge topdown decomposition, complementing cache/memory/backend event files.
- Risks: several entries intentionally reinterpret the same hardware event with different perf modifiers; if a consumer ignores `CounterMask`, `Invert`, or `EdgeDetect`, semantics change materially. The file also mixes counts of uops, counts of cycles, and counts of transitions under the same event family names.
- Study notes: study by delivery path: DSB, MITE, MS, then underdelivery and I-cache stalls. `IDQ.MS_*` versus `IDQ.MS_SWITCHES` is a useful distinction between sustained microcode delivery and switch penalties.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/ivb-metrics.json`
- Purpose: derived metric catalog for Ivy Bridge, combining raw PMU events into topdown, memory, FP, power, SMT, and summary metrics.
- Important symbols/config: each metric uses `MetricName`, `MetricExpr`, `MetricGroup`, and often `MetricThreshold`, `MetricConstraint`, or `ScaleUnit`. The file spans both simple ratios like residency/utilization and complex heuristic estimates such as `tma_memory_bound`, `tma_mem_latency`, and `tma_contested_accesses`.
- Dependencies: this is the most cross-linked file in the subset. It depends on raw events from cache/frontend/floating-point/memory files, on group labels from `metricgroups.json`, and on non-PMU sources like `msr@...`, `power@energy-pkg@`, `duration_time`, and `#SMT_on`/`#num_cpus_online` style runtime variables.
- Integration role: converts raw PMU events into user-facing perf metrics and topdown hierarchy nodes. It is effectively the semantic layer of the Ivy Bridge PMU description.
- Risks: some formulas reference events not visible in this subset under the exact same names, notably `DTLB_*_WALK_DURATION` and `ITLB_MISSES.WALK_DURATION`, while the visible virtual-memory file for Ice Lake used `WALK_PENDING`/`WALK_ACTIVE`; for Ivy Bridge, the backing definitions are not shown here. Many formulas are heuristic approximations with model-specific constants, so they should not be read as exact latencies.
- Study notes: read topdown roots first: `tma_frontend_bound`, `tma_bad_speculation`, `tma_backend_bound`, `tma_retiring`; then descend into L2/L3/L4 categories. The metric groups embedded in `MetricGroup` strings are as important as the formulas because they determine how perf presents the hierarchy.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/memory.json`
- Purpose: Ivy Bridge memory-pathology and precise-memory-transaction catalog, especially load-latency thresholding, misalignment, page-walk LLC misses, and DRAM-return offcore filters.
- Important symbols/config: `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` events all reuse `EventCode: 0xCD` with `MSRIndex: 0x3F6` and varying `MSRValue`, and they are restricted to `Counter: "3"` with `PEBS: "2"`. The `OFFCORE_RESPONSE.*.LLC_MISS.DRAM` events use MSR-programmed filters like the cache file.
- Dependencies: depends on PEBS-capable precise sampling and model-specific MSR threshold/filter programming. It complements `cache.json` by specializing the DRAM-return and latency-threshold cases.
- Integration role: supplies the raw events needed for precise long-latency load sampling and some memory-bound drilldowns.
- Risks: PMC3-only constraints are easy to violate if tooling ignores `Counter: "3"`. Threshold families are semantically similar but operationally exclusive because they share one threshold MSR; selecting multiple different thresholds simultaneously would require careful handling.
- Study notes: there are two major subdomains here: precise latency-threshold sampling and offcore-response DRAM filters. The latency threshold series is especially useful for binary-search style profiling of load-latency distributions.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/metricgroups.json`
- Purpose: dictionary of human-readable descriptions for metric-group labels used by the Ivy Bridge metric catalog.
- Important symbols/config: keys include broad thematic groups (`Backend`, `Power`, `Summary`), topdown levels (`TopdownL1`..`TopdownL6`, `tma_L*_group`), and issue/category helper groups like `tma_issueBW`, `tma_fetch_latency_group`, `tma_store_bound_group`.
- Dependencies: directly supports `MetricGroup` strings in `ivb-metrics.json`; it is metadata for presentation and organization rather than PMU collection.
- Integration role: stabilizes grouping vocabulary so metrics can be rendered and navigated consistently in perf UIs or reports.
- Risks: naming is not fully normalized: both `MachineClears` and `Machine_Clears` appear, as do `MemoryBW` and `Memory_BW`, `MemoryLat` and `Memory_Lat`. Consumers need to preserve exact keys instead of assuming canonicalized group names.
- Study notes: treat this as a taxonomy file. It is useful for understanding the intended hierarchy and for spotting aliases/inconsistencies in group naming.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/other.json`
- Purpose: small Ivy Bridge miscellaneous event file for privilege-level cycle accounting and lock-duration tracking.
- Important symbols/config: `CPL_CYCLES.RING0`, `CPL_CYCLES.RING123`, and `CPL_CYCLES.RING0_TRANS` expose privilege-mode residency/transition behavior; `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION` tracks cache lock duration due to split or uncacheable locks.
- Dependencies: the lock-cycle event complements similar lock/cache-pathology events in other files, while the CPL events can feed OS/user split analysis and kernel CPI-style metrics.
- Integration role: catches miscellaneous but operationally important events that do not fit cleanly into cache/frontend/fp/memory catalogs.
- Risks: the file is tiny, so semantics rest almost entirely on event naming and brief descriptions. `RING123` is a combined non-kernel bucket, not a true per-ring breakdown.
- Study notes: this is mainly a support file for mode attribution and lock-pathology observation. The `CPL_CYCLES` pair is the cleanest visible source for user-vs-kernel cycle partitioning in this subset.
