## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/metrics.json`
- Purpose: derived `perf` metric catalog for POWER10 core PMU events; it converts raw `PM_*` counters into CPI, IPC, miss-rate, locality, translation, and stall-breakdown metrics.
- Important symbols/config: `MetricName`, `MetricExpr`, `MetricGroup`, optional `ScaleUnit`, and human-facing `BriefDescription`. `MetricGroup` is semicolon-delimited in places, so one metric can appear in multiple views.
- Dependencies: most expressions depend on raw POWER10 events defined in sibling event JSONs (`pmc.json`, `pipeline.json`, `others.json`, `translation.json`) and some data-source events whose names match older POWER8-style catalogs. A few expressions depend on earlier derived metrics, e.g. `DCACHE_MISS_CPI` uses `DMISS_L3MISS_STALL_CPI` and `RUN_CPI`.
- Integration role: this is the highest-level user-facing layer for `perf stat` style reporting; renaming `MetricName` or changing formulas changes the exposed tooling interface.
- Risks: there is at least one duplicate metric name (`DISPATCH_STALL_FETCH_CPI` appears twice), one typo in a public metric (`EXEC_STALL_UNKOWN_CPI`), and many divisions have no explicit zero guard. Some descriptions say “percentage” while the expression is a raw ratio or lacks `* 100`, so unit consistency depends on external parser behavior.
- Study notes: the file is organized around pipeline phases (`DISPATCH_*`, `ISSUE_*`, `EXEC_*`, `COMPLETION_*`), then cache/memory reload provenance (`PM_DATA_FROM_*`, `PM_INST_FROM_*`), then translation/page-size metrics. `PM_RUN_INST_CMPL` is the dominant denominator for run-latch-qualified behavior.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/nest_metrics.json`
- Purpose: derived POWER10 nest / uncore metric catalog, focused on PowerBus pumps, XLINK/ALINK utilization, PCI bandwidth, and memory-controller bandwidth.
- Important symbols/config: each entry has `MetricName`, `MetricExpr`, `ScaleUnit`, and `AggregationMode: "PerChip"`. Expressions use `hv_24x7@...\,chip\=?@` syntax, so the file targets the hypervisor 24x7 PMU namespace rather than core PMCs.
- Dependencies: depends on hv_24x7 nest events such as `PM_PB_*`, `PM_XLINK*`, `PM_ALINK*`, `PM_MCS_*`, `PM_PCI*`, and `PM_PAU_CYC`. Escaped commas and `chip=?` placeholders are part of the event selector format.
- Integration role: provides per-chip utilization/bandwidth rollups that complement core metrics; this is the uncore view a `perf` user would query for interconnect or memory-system saturation.
- Risks: denominator handling is inconsistent. Some ratios use `1 + denominator` guards, while others divide directly and can hit zero. Several `ScaleUnit` values are opaque constants (`4`, `1.063%`, `2.56e-7GHz`) that encode conversion factors rather than plain units, so misinterpretation is easy.
- Study notes: the file is mostly templated repetition by lane pair (`P01`, `P23`) and by link index (`XLINK0..7`, `ALINK0..7`). `Memory_RD_BW_Chip` and `Memory_WR_BW_Chip` are the main aggregate bandwidth summaries.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/others.json`
- Purpose: small supplemental POWER10 raw-event catalog for miscellaneous events not grouped into the larger pipeline/PMC files.
- Important symbols/config: entries use `EventCode`, `EventName`, and `BriefDescription`; codes are hex strings with inconsistent width/padding.
- Dependencies: standalone raw PMU names such as `PM_ADJUNCT_CYC`, `PM_INST_DISP`, `PM_LD_DEMAND_MISS_L1`, `PM_NO_FETCH_IBUF_FULL_CYC`.
- Integration role: fills holes in the core event namespace that derived metrics may reference, especially state-qualified execution, alignment, and frontend-pressure events.
- Risks: sparse coverage means category boundaries are loose; consumers must merge this with sibling files to get a complete POWER10 event set. The mixed hex formatting can create churn in generators or diffs.
- Study notes: notable content includes adjunct-state accounting, 256-bit load finish events by port, unaligned load/store finish events, a strided-prefetch confirmation event, and fetch blockage from full instruction buffers.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/pipeline.json`
- Purpose: main POWER10 raw-event catalog for pipeline behavior: dispatch stalls, issue stalls, execution stalls, completion stalls, LSU/VSU finish, flushes, and some nest/TLB maintenance events.
- Important symbols/config: the core families are `PM_DISP_STALL_*`, `PM_EXEC_STALL_*`, `PM_CMPL_STALL_*`, `PM_LSU_*`, `PM_VSU_*`, `PM_FLUSH*`, `PM_BR_*`, and dispatch superslice counters. All use `EventCode` + `EventName` + `BriefDescription`.
- Dependencies: `metrics.json` heavily depends on this file; many derived metric names are direct wrappers over these raw events. The tail of the file includes long-code L2/NCU TLBIE events with special scaling notes in descriptions.
- Integration role: this is the primary source for microarchitectural attribution in POWER10 `perf` analysis; it provides the raw pieces behind CPI decomposition and frontend/backend stall diagnostics.
- Risks: several names differ only slightly (`PM_DISP_HELD_*` vs `PM_DISP_STALL_HELD_*`), so formula wiring is error-prone. The file mixes thread-pipeline events with L2/NCU maintenance events, which increases semantic spread inside one catalog.
- Study notes: read it by pipeline stage. Dispatch events explain why work could not enter execution, execution events explain where the oldest instruction waited, and completion events explain why finished work could not retire.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/pmc.json`
- Purpose: base POWER10 PMC/core accounting catalog: cycle counters, completed/finished instructions, run-latch-qualified variants, privilege-state counters, threshold exceptions, and PMC bookkeeping events.
- Important symbols/config: the anchor events for derived metrics are `PM_CYC`, `PM_RUN_CYC`, `PM_INST_CMPL`, `PM_RUN_INST_CMPL`, and `PM_INST_FIN`. The file also exposes `PM_PMC*_OVERFLOW`, `*_REWIND`, `*_SAVED`, and threshold exception events.
- Dependencies: `metrics.json` uses these base counters as denominators and normalization factors. State-qualified counters (`PM_HYPERVISOR_*`, `PM_PRIVILEGED_*`, `PM_ULTRAVISOR_*`) support privilege-aware studies.
- Integration role: supplies the architectural baseline for IPC/CPI-style formulas and the low-level PMC state useful for tooling/debug of speculative counting.
- Risks: this file mixes end-user-meaningful workload counters with PMC-control internals, so not every symbol is appropriate for public metrics. Changing names here would ripple broadly because many formulas depend on them.
- Study notes: `PM_RUN_*` counters are especially important because many POWER10 metrics normalize to run-latch-active time rather than wall cycles.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/translation.json`
- Purpose: minimal POWER10 supplemental catalog containing a few store/translation-adjacent raw events.
- Important symbols/config: `PM_ST_FWD`, `PM_ST_CMPL`, and `PM_ST_MISS_L1`.
- Dependencies: `PM_ST_MISS_L1` is consumed by derived miss-rate formulas; the others are useful standalone raw counters.
- Integration role: plugs small missing pieces into the POWER10 event namespace without duplicating the larger catalogs.
- Risks: the filename suggests translation-only scope, but two of the three visible events are generic store-path events; category naming is therefore loose.
- Study notes: this file is tiny, so it is best treated as an addendum to the main POWER10 catalogs rather than a self-contained subsystem.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/cache.json`
- Purpose: POWER8 data-cache and data-source event catalog, centered on L1 miss/reload provenance and TLB/tablewalk-related cache sources.
- Important symbols/config: the dominant family is `PM_DATA_FROM_*` with locality/source breakdowns (`L2`, `L3`, `LL4`, `RL2L3_*`, `DL2L3_*`, `LMEM`, `RMEM`, off-chip/on-chip cache). It also includes `PM_LD_REF_L1`, `PM_LD_MISS_L1`, `PM_ST_MISS_L1`, and reload-all counters.
- Dependencies: descriptions frequently mention `MMCR1[16]`, so event semantics change based on PMU configuration. Names here match many source identifiers used by derived locality metrics elsewhere in the tree.
- Integration role: provides the raw source-of-data taxonomy needed for cache-miss and locality analysis on POWER8.
- Risks: there is visible overlap with `power8/memory.json` for several `PM_DATA_FROM_*` names, so any merge/generation step must handle duplicates consistently. Many `PublicDescription` fields are empty or redundant.
- Study notes: group events into “local cache”, “same-chip peer cache”, “remote/distant peer cache”, and “memory/L4” buckets; that is the mental model the file encodes.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/floating-point.json`
- Purpose: tiny POWER8 catalog exposing only two FXU occupancy states despite the floating-point filename.
- Important symbols/config: `PM_FXU_BUSY` and `PM_FXU_IDLE`.
- Dependencies: standalone raw counters; no visible derived formulas in this prompt depend on them.
- Integration role: likely a narrow supplement for utilization studies where FXU saturation or idleness matters.
- Risks: file/category naming is misleading because the visible events are fixed-point execution-unit state, not floating-point operations.
- Study notes: because the file is so small, its main value is documenting that POWER8’s event catalogs are partitioned by topic only loosely, not strictly.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/frontend.json`
- Purpose: POWER8 frontend and branch event catalog covering branch outcomes, instruction-source locality, IERAT/ITLB behavior, and instruction pump prediction.
- Important symbols/config: key families are `PM_BR_*`, `PM_INST_FROM_*`, `PM_IERAT_RELOAD*`, `PM_ITLB_MISS`, `PM_L1_ICACHE_MISS`, `PM_L1_ICACHE_RELOADED_*`, and pump-scope events (`*_PUMP_*`).
- Dependencies: many descriptions mention `MMCR1[17]`, indicating configuration-dependent inclusion of prefetches in instruction-source events.
- Integration role: provides the raw ingredients for frontend miss-rate, instruction locality, and branch-prediction analysis on POWER8.
- Risks: symbol overlap is high: `PM_INST_CMPL`, `PM_INST_DISP`, and various `PM_INST_FROM_*` names can collide conceptually with other files or other generations. Some descriptions are terse or inconsistent.
- Study notes: the file mixes classic branch counters with a detailed instruction-reload provenance lattice; the latter mirrors the data-side structure seen in `cache.json`.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/marked.json`
- Purpose: large POWER8 marked/sampled-event catalog for latency-oriented profiling of a sampled instruction, load, store, or translation event.
- Important symbols/config: almost every family has both occurrence and latency forms, commonly `PM_MRK_*` and `PM_MRK_*_CYC`. Coverage includes branch behavior, cache-source provenance, DERAT/DTLB misses by page size, fabric responses, marked dispatch/issue/finish/complete, and store pipeline timing.
- Dependencies: this catalog assumes marked-instruction support in the PMU; it complements, rather than replaces, the non-marked frontend/cache/memory catalogs.
- Integration role: enables sampled latency attribution instead of just aggregate counting, which is critical for deep performance investigations.
- Risks: the matrix is large and repetitive, so naming or code mismatches are easy to introduce. Many descriptions are minimal and `PublicDescription` is often empty, so the file is harder to audit semantically than the non-marked catalogs.
- Study notes: the strongest pattern is pairing “where data came from” with “how many cycles it took.” That makes this file the latency analogue of the raw source-provenance files.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/memory.json`
- Purpose: POWER8 memory/pump-scope catalog for broader nest/memory locality behavior, including pump prediction correctness, memory-source events, and some translation-source events.
- Important symbols/config: `PM_*PUMP_*` families exist at all-data, demand-load, and scope-specific levels (`CHIP`, `GRP`, `SYS`); memory provenance includes `PM_DATA_FROM_LMEM/RMEM/DMEM/RL4`; translation-source events include `PM_DPTEG_FROM_*`; `PM_NEST_REF_CLK` has an explicit scaling note in the description.
- Dependencies: overlaps substantially with `cache.json` for some `PM_DATA_FROM_*` names, but emphasizes pump prediction and nest/memory behavior rather than cache-only reload accounting.
- Integration role: extends the architecture view from cache-source attribution to broader fabric/pump speculation and nest reference timing.
- Risks: duplicate event names across files are visible in this subset, so catalog consumers must reconcile overlaps carefully. Some descriptions embed required post-processing rules, e.g. `PM_NEST_REF_CLK` must be multiplied by 4.
- Study notes: read this as the “macro locality” companion to `cache.json`: cache focuses on where a reload came from, memory adds how the pump/fabric predicted and sourced it.
