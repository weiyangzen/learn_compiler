## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/pipeline.json`
- Purpose: core-pipeline PMU event catalog for Ivy Bridge, covering branch execution/retirement, clocks, cycle activity, decode stalls, uop issue/execute/retire, machine clears, load blocking, divider usage, and port dispatch.
- Important symbols/configuration: each object encodes a perf event name plus raw programming fields such as `EventCode`, `UMask`, optional `CounterMask`, `EdgeDetect`, `Invert`, `AnyThread`, `PEBS`, and counter placement like `0,1,2,3` vs `Fixed counter N`.
- Dependencies: metric/formula files can reference these names directly, especially topdown-style events such as `BR_MISP_RETIRED.*`, `CPU_CLK_UNHALTED.*`, `CYCLE_ACTIVITY.*`, `IDQ/RS/UOPS_*`, `RESOURCE_STALLS.*`, and `ARITH.FPU_DIV_ACTIVE`.
- Integration role: this is the base symbolic layer perf needs before derived metrics can express frontend/backend, branch, divider, and port-utilization behavior on Ivy Bridge.
- Risks: several entries are near-aliases with subtle semantics (`CPU_CLK_THREAD_UNHALTED.*` vs `CPU_CLK_UNHALTED.*`, `*_P` vs fixed counters, speculative `BR_*_EXEC` vs retired `BR_*_RETIRED`), so formulas can silently mix incompatible domains.
- Risks: precise-sampling constraints matter; `PEBS` events and fixed counters are not interchangeable with generic counter events, and `AnyThread` changes per-thread vs per-core interpretation.
- Study notes: treat this file as the architectural vocabulary for pipeline analysis; group it mentally into clocks, speculation, stalls, memory-related backend pressure, and execution-port pressure.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/uncore-cache.json`
- Purpose: uncore LLC/CBox event table for Ivy Bridge, focused on cache lookup state breakdowns and cross-snoop responses.
- Important symbols/configuration: all events are `PerPkg: 1`, `Unit: "CBOX"`, use only counters `0,1`, and classify LLC accesses by requester/type plus MESI result through `UNC_CBO_CACHE_LOOKUP.*` and `UNC_CBO_XSNP_RESPONSE.*`.
- Dependencies: higher-level cache-coherency or socket-level diagnostics can build on these names, but the formulas are not in this prompt.
- Integration role: provides package-wide uncore observability that complements core-side `MEM_LOAD_*` events; it can explain whether LLC hits/misses or snoop traffic came from reads, writes, external snoops, or eviction paths.
- Risks: the same `EventCode` with dense `UMask` encodings makes copy/paste mistakes easy; interpreting `MISS/HIT/HITM` also requires knowing whether the origin was xcore, external, or eviction traffic.
- Study notes: read these as coherence-state counters, not generic cache-hit counters; the `Unit` and `PerPkg` fields are essential because these are socket resources, not per-thread PMUs.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/uncore-interconnect.json`
- Purpose: uncore arbiter/interconnect counters for request occupancy, request volume, coherency tracker pressure, and socket clocking.
- Important symbols/configuration: `Unit: "ARB"` events expose occupancy-style counters (`UNC_ARB_*_OCCUPANCY.*`) and allocation counters (`UNC_ARB_*_REQUESTS.*`), with `CounterMask` used to derive thresholded cycle counts.
- Dependencies: derived bandwidth/latency/socket-frequency metrics can use these events directly or alongside memory-controller counters from elsewhere.
- Integration role: gives the package-level queueing/backpressure view between LLC/requesters and memory-controller return paths; useful when core events show offcore stalls but not why the socket fabric is saturated.
- Risks: occupancy counters accumulate weighted outstanding requests, not plain cycles, so they are easy to misread unless normalized against time or request counts.
- Study notes: `UNC_CLOCK.SOCKET` is especially important because it supplies an uncore clock basis for frequency-style formulas.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/virtual-memory.json`
- Purpose: virtual-memory and translation-path event definitions for Ivy Bridge, covering DTLB/ITLB misses, STLB hits, page walks, EPT walk cycles, and TLB flushes.
- Important symbols/configuration: the key families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `EPT.WALK_CYCLES`, `ITLB.ITLB_FLUSH`, and `TLB_FLUSH.*`; `WALK_DURATION` counters are cycle-based while `MISS_CAUSES_A_WALK` and `WALK_COMPLETED` are event counts.
- Dependencies: topdown memory/TLB metrics can estimate latency by combining STLB-hit proxies with page-walk duration counters.
- Integration role: these events bridge memory locality analysis and address-translation overhead, enabling perf to distinguish cache problems from translation problems.
- Risks: walk count and walk duration are different dimensions; formulas that compare them directly without normalization will be misleading.
- Study notes: the file is organized cleanly by load, store, instruction, and flush behavior; `EPT.WALK_CYCLES` is the standout virtualization-specific hook.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/cache.json`
- Purpose: Ivytown core-cache and offcore-access event catalog, spanning L1/L2/LLC behavior, memory-load source attribution, lock/store traffic, and offcore request/outstanding counts.
- Important symbols/configuration: key families are `L1D_*`, `L2_*`, `LONGEST_LAT_CACHE.*`, `MEM_LOAD_UOPS_*`, `MEM_UOPS_RETIRED.*`, `OFFCORE_REQUESTS*`, and `OFFCORE_RESPONSE.*`; many `OFFCORE_RESPONSE` entries require dual `EventCode` values plus explicit `MSRIndex`/`MSRValue` filters.
- Dependencies: the metrics file heavily depends on these events for cache-miss MPKI, data-source attribution, memory latency/bandwidth, false sharing, NUMA, and store-bound analysis.
- Integration role: this is the main bridge between core execution and uncore/memory behavior; it supplies both simple cache counters and the filtered offcore-response encodings needed for source-level latency attribution.
- Risks: `OFFCORE_RESPONSE` events are easy to misuse because their meaning lives in the `MSRValue` filter as much as the event name; one wrong filter changes the sampled traffic class completely.
- Risks: many load-source events are PEBS-only or precise-oriented, so they are not fungible with generic counts when building formulas or sampling profiles.
- Study notes: separate the file into three tiers when reading it: private-cache events, precise retired memory-source events, and filtered offcore-response encodings.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/counter.json`
- Purpose: declares PMU counter inventory per Ivytown unit.
- Important symbols/configuration: each object names a `Unit` and the number of `CountersNumFixed` and `CountersNumGeneric`; core has `3` fixed and `4` generic, while uncore units vary (`CBOX`, `HA`, `iMC`, `IRP`, `PCU`, `QPI`, `R2PCIe`, `R3QPI`, `UBOX`).
- Dependencies: event schedulers, validation logic, and tooling that decides multiplexing feasibility depend on these capacities.
- Integration role: this file constrains how many events per PMU unit can be collected concurrently and explains why some units must multiplex earlier than others.
- Risks: formulas or event groups that assume homogeneous counter availability across units will overcommit scarce units like `IRP` or `UBOX`.
- Study notes: this is infrastructure metadata rather than semantic PMU data, but it is critical for understanding grouping and multiplexing behavior.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/floating-point.json`
- Purpose: Ivytown FP/SIMD event catalog for assists, scalar/vector FP compute issue, AVX transition assists, and SIMD move elimination.
- Important symbols/configuration: event families include `FP_ASSIST.*`, `FP_COMP_OPS_EXE.*`, `SIMD_FP_256.*`, `MOVE_ELIMINATION.SIMD_*`, and `OTHER_ASSISTS.AVX_*`; 128-bit SSE/AVX and 256-bit SIMD are encoded separately.
- Dependencies: `ivt-metrics.json` uses these events for FP arithmetic share, scalar/vector mix, vector width mix, x87 approximation, and GFLOPS.
- Integration role: this file provides the raw FP execution and penalty signals needed to distinguish actual floating-point work from vector-transition or denormal-assist overhead.
- Risks: event descriptions say “issued this cycle” while some derived metrics talk about retired behavior; mixing count-domain assumptions can skew ratios.
- Study notes: the split between `FP_COMP_OPS_EXE.*` and `SIMD_FP_256.*` is the key architectural distinction for 128-bit vs 256-bit vector accounting.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/frontend.json`
- Purpose: Ivytown frontend/decode/uop-delivery event table for branch resteers, DSB/MITE transitions, I-cache behavior, IDQ delivery, and frontend under-delivery.
- Important symbols/configuration: major families are `BACLEARS.*`, `DSB2MITE_SWITCHES.*`, `DSB_FILL.*`, `ICACHE.*`, `IDQ.*`, and `IDQ_UOPS_NOT_DELIVERED.*`; `CounterMask`, `EdgeDetect`, and `Invert` are used heavily to turn base signals into cycle or occurrence style counters.
- Dependencies: `ivt-metrics.json` consumes these events for frontend-bound, fetch-latency, fetch-bandwidth, DSB/MITE/MS switch, icache-miss, and LCP-related diagnostics.
- Integration role: this is the frontend side of topdown analysis, providing the raw uop-supply signals that pair with backend `UOPS_*`, `RS_EVENTS.*`, and retirement counters.
- Risks: many `IDQ.*` names differ only by source path or counting mode; confusing `*_UOPS`, `*_CYCLES`, and `*_OCCUR` materially changes interpretation.
- Study notes: mentally partition the file into fetch-path selection (`DSB`, `MITE`, `MS`), fetch miss/stall causes (`ICACHE`, resteers), and delivery shortfall (`IDQ_UOPS_NOT_DELIVERED`).

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/ivt-metrics.json`
- Purpose: large derived-metric library for Ivytown, implementing topdown breakdown, memory hierarchy diagnosis, FP mix, power/SMT/system summaries, and socket/uncore summaries.
- Important symbols/configuration: each metric uses `MetricName`, `MetricExpr`, `MetricGroup`, and often `MetricThreshold`, `ScaleUnit`, or `MetricConstraint`; formulas reference both raw event names and synthetic helper metrics such as `tma_info_thread_clks`, `tma_info_thread_slots`, and `tma_info_system_time`.
- Dependencies: this file depends transitively on nearly every core/uncore event file in the prompt, plus external metric namespaces like `msr@...@`, `cstate_*`, `power@...@`, and some uncore events not shown here such as `UNC_M_CAS_COUNT.*` and `UNC_C_TOR_*`.
- Integration role: it is the semantic layer that turns raw PMU names into actionable performance diagnoses, especially Intel topdown categories (`tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, `tma_retiring`) and their descendants.
- Risks: formula integrity is fragile because names, units, and count domains must align; several expressions rely on `NO_GROUP_EVENTS` or SMT-sensitive branches, so grouping or multiplexing errors can distort results badly.
- Risks: some formulas reference events not present in the visible subset, so this file is not self-contained; successful evaluation depends on the wider PMU event database and perf metric parser behavior.
- Study notes: start with helper metrics (`tma_info_*`), then level-1 topdown metrics, then descend into L2/L3/L4/L5/L6 groups; the group tags are the navigation index for this file.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/memory.json`
- Purpose: Ivytown memory/latency/offcore-miss event catalog emphasizing memory-order machine clears, PEBS load-latency thresholding, misaligned accesses, and LLC-miss offcore-response filters.
- Important symbols/configuration: `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` and `PRECISE_STORE` are PMC3/PEBS-focused and require `MSRIndex: 0x3F6` threshold programming; `OFFCORE_RESPONSE.*LLC_MISS*` events use dual event codes with `MSRIndex`/`MSRValue` encodings to select request and response classes.
- Dependencies: topdown memory formulas rely on the precise memory-source events from `cache.json`, while this file extends them with explicit LLC-miss and remote/local DRAM filters.
- Integration role: augments generic cache/offcore events with precise latency-threshold sampling and richer miss-source decomposition, especially for NUMA and remote-cache analysis.
- Risks: the descriptions include some apparent wording inconsistencies, for example `ALL_DATA_RD.LLC_MISS.ANY_RESPONSE` says “hits the LLC”; the raw naming/filter pair is more trustworthy than the prose.
- Risks: all thresholded `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` variants share the same base event and differ only by MSR threshold, so concurrent collection may collide or need careful programming.
- Study notes: this file is best read as “advanced memory diagnostics”: precise latency buckets, misalignment, and filtered offcore miss provenance.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/metricgroups.json`
- Purpose: defines human-readable descriptions for metric groups referenced by `MetricGroup` fields in the metrics file.
- Important symbols/configuration: keys cover topdown levels (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), topical buckets (`MemoryBW`, `Frontend`, `Flops`, `SoC`, `SMT`), and issue-oriented tags (`tma_issue*`).
- Dependencies: `ivt-metrics.json` relies on these identifiers for grouping, browsing, and documentation; the file itself contains no formulas or PMU programming.
- Integration role: this is metadata that makes the metrics navigable in tooling and keeps the large metric set organized by hierarchy and theme.
- Risks: naming variants coexist (`MachineClears` and `Machine_Clears`, `MemoryBW` and `Memory_BW`), so consumers must not assume normalized group names.
- Study notes: use this file as the legend for interpreting `MetricGroup` strings in the metrics catalog.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/other.json`
- Purpose: small miscellaneous Ivytown event file covering privilege-level cycle accounting and split/UC lock duration.
- Important symbols/configuration: `CPL_CYCLES.RING0`, `RING0_TRANS`, `RING123`, and `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION` are the only exposed events here.
- Dependencies: kernel-vs-user utilization metrics or lock-path diagnostics can consume these names; some power/OS metrics in the metrics file also depend on privilege-separated clocks via other clock events.
- Integration role: fills semantic gaps not covered by frontend/cache/memory/FP files, particularly OS mode residency and split-lock timing.
- Risks: `RING0_TRANS` is edge-detected interval counting, not raw time; it should not be compared directly with `RING0` or `RING123` cycle counters without normalization.
- Study notes: despite its size, this file matters because privilege-level and split-lock behavior often explain anomalies seen elsewhere in the PMU stack.
