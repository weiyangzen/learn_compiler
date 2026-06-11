## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/bdx-metrics.json`
Purpose: Broadwell Xeon metric catalog for `perf`, mixing simple derived ratios (`cpi`, cache/TLB MPIs, bandwidth) with a very large Topdown Microarchitecture Analysis (TMA) tree (`tma_*`). It defines user-facing metric names, formulas, units, groups, thresholds, and occasional public descriptions.

Important symbols/configuration:
- Core power/state metrics use pseudo-events like `cstate_core@...@`, `cstate_pkg@...@`, `msr@tsc@`, `msr@aperf@`, `msr@smi@`.
- Many formulas depend on built-in runtime variables such as `duration_time`, `#num_cores`, `#num_packages`, `#num_dies`, `#num_cpus_online`, `#SMT_on`, `#core_wide`, `#SYSTEM_TSC_FREQ`.
- TMA hierarchy roots are `tma_frontend_bound`, `tma_bad_speculation`, `tma_backend_bound`, `tma_retiring`; many later metrics are algebra over those.
- Grouping is dense and multi-tagged via `MetricGroup`; `MetricThreshold` encodes heuristic warning conditions.
- Formulas reference both core PMU events and uncore events, including `cbox@...@`, `UNC_M_*`, `UNC_Q_*`, `OFFCORE_RESPONSE.*`, `OFFCORE_REQUESTS_*`.

Dependencies:
- Depends heavily on event names defined in sibling BroadwellX event JSONs such as `cache.json`, `frontend.json`, `floating-point.json`, `memory.json`, and likely other architecture files not shown.
- Depends on `metricgroups.json` for semantic grouping labels.
- Offcore formulas rely on encoded offcore-response event variants defined in `cache.json` and `memory.json`.

Integration role:
- This is the semantic layer on top of raw PMU events: raw JSON event tables expose counters, while this file exposes analyst-facing KPIs and TMA drilldowns.
- It bridges core, uncore, SMT, NUMA, power, and TSX-related signals into consistent `perf stat`-style derived metrics.

Risks:
- Many expressions divide by event counts or derived totals; zero denominators are a real concern, although a few formulas guard with `if ... else`.
- Several metrics are approximation heuristics rather than exact measurements (`roughly estimates`, latency constants like `41`, `60`, `200`, `310`).
- SMT-sensitive formulas branch on `#SMT_on`; interpretation changes between per-thread and per-core domains.
- Some metric inputs rely on events with errata in other files, so derived metrics inherit those caveats.
- Offcore and uncore metrics can be limited by counter availability and grouping constraints such as `NO_GROUP_EVENTS` or `NO_GROUP_EVENTS_SMT`.

Study notes:
- Read this as a dependency graph, not a flat list: start with TMA L1 nodes, then L2/L3/L4 descendants.
- Separate “mechanical ratios” (`*_per_instr`, `*_bandwidth_*`) from “heuristic TMA” metrics.
- The `tma_info_*` metrics are infrastructure metrics reused by many higher-level formulas.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/cache.json`
Purpose: Raw cache/offcore/load-source event definitions for BroadwellX core PMU and special offcore MSR-programmed events.

Important symbols/configuration:
- Standard cache events: `L1D.REPLACEMENT`, `L1D_PEND_MISS.*`, `L2_LINES_*`, `L2_RQSTS.*`, `L2_TRANS.*`, `LONGEST_LAT_CACHE.*`.
- Load-source PEBS events: `MEM_LOAD_UOPS_RETIRED.*`, `MEM_LOAD_UOPS_L3_HIT_RETIRED.*`, `MEM_LOAD_UOPS_L3_MISS_RETIRED.*`.
- Offcore queue pressure/latency signals: `OFFCORE_REQUESTS.*`, `OFFCORE_REQUESTS_BUFFER.SQ_FULL`, `OFFCORE_REQUESTS_OUTSTANDING.*`.
- `OFFCORE_RESPONSE...` entries are special: `EventCode` is `0xB7, 0xBB` and actual filter semantics come from `MSRIndex`/`MSRValue`.
- Some events carry `AnyThread`, `CounterMask`, `EdgeDetect`, `Data_LA`, `PEBS`, and `Errata`.

Dependencies:
- TMA and derived metrics in `bdx-metrics.json` use many of these exact names.
- Offcore response variants are prerequisites for NUMA, cache-snoop, false-sharing, and memory-latency metrics.

Integration role:
- Supplies the architectural cache hierarchy vocabulary that higher-level metrics consume.
- Encodes both ordinary programmable events and Broadwell-specific offcore filter encodings needed for precise LLC/local/remote traffic accounting.

Risks:
- Multiple entries carry errata (`BDM100`, `BDE70`, `BDM35`, `BDM76`), so downstream metrics can be skewed.
- PEBS/Data_LA-only events imply stricter sampling/collection requirements.
- `OFFCORE_RESPONSE` programming is fragile: wrong MSR pair or incompatible grouping can invalidate counts.
- `Counter` restrictions matter; some events are only valid on counter 2 or 3.

Study notes:
- Distinguish three layers: L1/L2 structural events, retired load source attribution, and offcore-response MSR-filtered events.
- `MEM_LOAD_UOPS_*` and `OFFCORE_RESPONSE.*` are the main building blocks for NUMA and coherence metrics in `bdx-metrics.json`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/counter.json`
Purpose: Inventory of available fixed and generic counters per PMU unit for BroadwellX.

Important symbols/configuration:
- Core PMU: `CountersNumFixed: 3`, `CountersNumGeneric: 4`.
- Uncore units listed include `CBOX`, `HA`, `IRP`, `PCU`, `QPI`, `R2PCIe`, `R3QPI`, `SBOX`, `UBOX`, `iMC`, each with per-unit generic/fixed counts.

Dependencies:
- Higher-level event scheduling and multiplexing must respect these counts.
- Metrics mixing core and uncore events implicitly depend on this hardware budget.

Integration role:
- Hardware capability description used by `perf` event scheduling/planning for BroadwellX.
- Explains why some metric sets require multiplexing or cannot be grouped together.

Risks:
- Broad metric formulas in `bdx-metrics.json` can exceed available counters, especially when combining core, offcore, and uncore sources.
- Uncore units have heterogeneous capacities; assuming “4 everywhere” would be wrong.

Study notes:
- This file is small but operationally important: it explains collection pressure and why `tma_info_system_mux` exists as a metric.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/floating-point.json`
Purpose: Raw floating-point and SIMD-related event definitions for retired FP arithmetic, FP assists, SIMD move elimination, AVX/SSE transition assists, and SIMD PRF pressure.

Important symbols/configuration:
- Main arithmetic family: `FP_ARITH_INST_RETIRED.*` split by scalar/vector width and precision.
- Composite aliases exist, e.g. `4_FLOPS`, `DOUBLE`, `PACKED`, `SINGLE`, `VECTOR`.
- Assist/transition events: `FP_ASSIST.*`, `OTHER_ASSISTS.AVX_TO_SSE`, `OTHER_ASSISTS.SSE_TO_AVX`.
- Backend pressure event: `UOP_DISPATCHES_CANCELLED.SIMD_PRF`.
- Public descriptions repeatedly note DAZ/FTZ requirements in MXCSR for correct event use.

Dependencies:
- `bdx-metrics.json` uses these for `tma_fp_*`, `tma_x87_use`, `tma_assists`, `tma_info_core_flopc`, and `tma_info_system_gflops`.

Integration role:
- Provides the low-level FP execution/retirement signals needed for HPC and instruction-mix metrics.
- Lets higher-level metrics distinguish scalar vs vector width and detect penalty modes like AVX/SSE transitions.

Risks:
- Counts intentionally overcount in FMA/DPP cases; many descriptions state double-counting behavior.
- MXCSR DAZ/FTZ dependence means counts can be configuration-sensitive.
- Errata on transition assists (`BDM30`) affects any metric or study using those events.

Study notes:
- The file mixes “instruction counts” and “operation-ish counts”; do not treat every retired event as one FLOP.
- `VECTOR`/`PACKED` are umbrella events, while 128b/256b entries are better for width-specific analysis.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/frontend.json`
Purpose: Raw front-end event definitions for branch resteers, icache behavior, DSB/MITE/MS delivery, and front-end underdelivery.

Important symbols/configuration:
- Branch/front-end control: `BACLEARS.ANY`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`.
- I-cache: `ICACHE.HIT`, `ICACHE.MISSES`, `ICACHE.IFDATA_STALL`.
- Delivery-path accounting: `IDQ.DSB_*`, `IDQ.MITE_*`, `IDQ.MS_*`, `IDQ.EMPTY`.
- Front-end starvation signal: `IDQ_UOPS_NOT_DELIVERED.*`, including `CORE`, `CYCLES_0_UOPS_DELIV.CORE`, and “FE was OK” inverted form.
- Uses `CounterMask`, `EdgeDetect`, and sometimes semantically overloaded `UMask` families.

Dependencies:
- TMA frontend metrics in `bdx-metrics.json` depend directly on these names: `tma_frontend_bound`, `tma_fetch_latency`, `tma_fetch_bandwidth`, `tma_dsb`, `tma_mite`, `tma_dsb_switches`, `tma_ms_switches`, `tma_lcp`, `tma_branch_resteers`, `tma_unknown_branches`.

Integration role:
- Supplies the front-end path decomposition necessary for Topdown analysis: how much work came from DSB vs MITE vs MS, and where fetch/decode bandwidth or latency is lost.

Risks:
- Several events count delivery to IDQ while allowing bypass semantics, so they are not pure “decoder only” counts.
- `IDQ_UOPS_NOT_DELIVERED` semantics are conditional on backend not being stalled; misreading them as absolute front-end failure is risky.
- Edge-triggered events (`IDQ.MS_SWITCHES`) measure transitions, not sustained occupancy.

Study notes:
- Read these as path and starvation instrumentation, not simply branch metrics.
- The DSB/MITE/MS split is central to understanding many `tma_*` frontend submetrics.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/memory.json`
Purpose: BroadwellX memory/transactional-memory/raw latency event definitions, especially TSX/HLE/RTM abort taxonomy, misalignment, machine clears from memory ordering, load-latency PEBS thresholds, and LLC-miss offcore response filters.

Important symbols/configuration:
- TSX/HLE families: `HLE_RETIRED.*`, `RTM_RETIRED.*`, `TX_EXEC.MISC*`, `TX_MEM.*`.
- Memory-ordering clear: `MACHINE_CLEARS.MEMORY_ORDERING`.
- Load-latency sampling: `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_{4,8,16,32,64,128,256,512}` with `MSRIndex 0x3F6`, threshold `MSRValue`, `PEBS: 2`, and counter restriction to `3`.
- Split access signals: `MISALIGN_MEM_REF.LOADS/STORES`.
- Numerous `OFFCORE_RESPONSE.*.LLC_MISS.*` entries encode local/remote DRAM and remote cache outcomes via MSR filters.

Dependencies:
- `bdx-metrics.json` uses several offcore-response names for false sharing, remote/local memory, bandwidth, and store-latency heuristics.
- TSX-related raw events are available here even though the shown metric file only lightly exposes transactional behavior.

Integration role:
- Extends cache/offcore coverage into miss destination classification and transactional-memory diagnosis.
- Provides thresholded PEBS latency hooks rather than direct average-latency formulas.

Risks:
- Many PEBS load-latency events carry errata (`BDM100`, `BDM35`) and are limited to counter 3.
- TSX/HLE events are specialized and easy to misinterpret as abort causes rather than executed abort-condition classes.
- Offcore miss classification again relies on exact MSR encodings and compatible scheduling.

Study notes:
- This file is two distinct domains: TSX diagnostics and memory-latency/offcore-miss classification.
- The load-latency threshold events are useful for latency distribution sampling, not exact average latency alone.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/metricgroups.json`
Purpose: Registry of metric-group names to brief descriptions, mostly for TMA and topical grouping labels.

Important symbols/configuration:
- Defines broad topical labels such as `Backend`, `Frontend`, `MemoryBW`, `Power`, `SoC`, `Summary`, `SMT`.
- Defines TMA hierarchy labels `TopdownL1` through `TopdownL6` and mirrored `tma_L*_group`.
- Defines contributor-group labels like `tma_backend_bound_group`, `tma_fetch_latency_group`, `tma_ports_utilization_group`.
- Defines issue-oriented tags like `tma_issueBW`, `tma_issueTLB`, `tma_issueMC`, `tma_issueSyncxn`.

Dependencies:
- `bdx-metrics.json` references these group keys extensively in `MetricGroup` and `MetricgroupNoGroup`.

Integration role:
- Gives stable taxonomy for browsing/filtering metrics and for organizing TMA drilldowns in tooling or reports.
- Separates semantic grouping from metric formula definitions.

Risks:
- This is descriptive metadata only; mismatches between group names here and group strings in metrics would degrade discoverability rather than counting.
- Near-duplicate labels exist (`MachineClears` and `Machine_Clears`, `MemoryBW` and `Memory_BW`), which can fragment consumers if they assume normalization.

Study notes:
- Useful as the index for understanding the huge `bdx-metrics.json` namespace.
- The duplicate/variant naming is worth watching if building automated group consumers.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/other.json`
Purpose: Small miscellaneous event table for privilege-level cycle accounting and lock-duration behavior not covered in the other thematic files.

Important symbols/configuration:
- Privilege events: `CPL_CYCLES.RING0`, `CPL_CYCLES.RING0_TRANS`, `CPL_CYCLES.RING123`.
- Lock penalty event: `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION`.
- Includes `CounterMask` and `EdgeDetect` for ring transition counting.

Dependencies:
- Kernel/user utilization metrics in `bdx-metrics.json` can be correlated with these raw signals, though the shown metrics mostly use architected `:k` modifiers rather than these exact events.

Integration role:
- Provides supplemental observability for OS activity and very expensive UC/split-lock conditions.
- Complements cache-lock events in `cache.json`.

Risks:
- Small file, but the lock event describes severe serialization/penalty behavior; it is easy to ignore despite being diagnostically high-value.
- Ring transition counts are intervals/transitions, not time percentages.

Study notes:
- Treat this as the “misc low-level diagnostics” bucket for privileged execution and pathological locking behavior.
