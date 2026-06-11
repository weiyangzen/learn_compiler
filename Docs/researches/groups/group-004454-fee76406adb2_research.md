## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/translation.json`
Purpose: a Power8 PMU event table focused on translation behavior: DERAT/DTLB miss counts and page-table-entry reload source attribution. It is pure data: each object carries `EventCode`, `EventName`, `BriefDescription`, and sometimes `PublicDescription`.

Important symbols/configuration: page-size-specific miss events (`PM_DERAT_MISS_*`, `PM_DTLB_MISS_*`), aggregate miss events (`PM_DTLB_MISS`, `PM_TLB_MISS`, `PM_LSU_DERAT_MISS`), and reload-source breakdowns (`PM_DPTEG_FROM_L2`, `..._L3`, `..._LMEM`, `..._RL2L3_*`, `..._DL2L3_*`, `..._OFF_CHIP_CACHE`). Dependencies are mostly semantic: downstream tooling must map metric/event names to these exact strings and parse hex codes consistently.

Integration role: this file is the translation-focused event catalog for Power8 under `tools/perf/pmu-events`, likely paired with architecture-specific metric/event loaders. It complements later Power9 files by exposing the same kind of source-locality decomposition for TLB reloads.

Risks: `PublicDescription` is usually empty, so user-facing help will rely on terse `BriefDescription`; source names are similar enough to confuse remote/distant or cache/memory distinctions; page-size naming is architecture-sensitive and easy to misread during cross-generation comparisons.

Study notes: treat the file as a taxonomy of translation misses by page size and reload origin. The most useful clusters are aggregate miss counters versus locality/source counters, since metrics can combine them into rate and locality views.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/cache.json`
Purpose: a small Power9 event slice labeled `cache.json`, but it mixes cache-source events with completion-stall, threshold, and marked-translation events. This is a curated subset rather than a strict “cache only” schema.

Important symbols: cache/instruction-source events like `PM_INST_FROM_ON_CHIP_CACHE`, `PM_INST_FROM_RL4`, `PM_INST_FROM_RL2L3_*`; stall events such as `PM_CMPLU_STALL_DMISS_L2L3`, `..._LMQ_FULL`, `..._LOAD_FINISH`, `..._LHS`; and a marked translation event `PM_MRK_DPTEG_FROM_L2_MEPF`. Dependencies are cross-file by name: several symbols here are later referenced by `metrics.json` CPI formulas.

Integration role: contributes base counters used to characterize cache hit/miss sourcing and stall reasons for Power9 perf analysis. It overlaps with broader event inventories in `frontend.json`, `memory.json`, `other.json`, and `pipeline.json`, so category boundaries are organizational rather than exclusive.

Risks: category drift is obvious here, which makes automated reasoning by filename alone unreliable; event-code formatting varies in hex width/case; the table is incomplete relative to the larger Power9 corpus, so consumers should not assume coverage of all cache-related counters from this file alone.

Study notes: read this file as a sampling of frequently used cache and CPI-stack ingredients. The two main threads are “where did a reload come from?” and “which pipeline condition stalled completion?”

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/floating-point.json`
Purpose: despite the filename, this file is a very small mixed bag rather than a broad FP catalog. It contains one marked-load latency event, one memory-threshold control event, one radix page-walk-cache event, one flush event, one marked DERAT page-size event, and one threshold-status event.

Important symbols: `PM_MRK_DATA_FROM_L2_DISP_CONFLICT_LDHITST_CYC`, `PM_MEM_LOC_THRESH_IFU`, `PM_RADIX_PWC_L2_PDE_FROM_L2`, `PM_FLUSH_COMPLETION`, `PM_MRK_DERAT_MISS_64K`, `PM_THRESH_NOT_MET`. Dependencies are mostly by exact event-name reuse in metric expressions or perf event resolution logic; there is no local formula layer here.

Integration role: acts as a supplemental category file, not a standalone floating-point definition set. The visible content suggests the directory’s category files may be assembled for discoverability rather than strict topic purity.

Risks: the filename is misleading if used for automated grouping; sparse content means consumers expecting comprehensive FP coverage will miss many relevant events defined elsewhere (`marked.json`, `other.json`, `pipeline.json`).

Study notes: this file is best treated as a residue bucket for a few specialized Power9 counters. Its most interesting visible item is the radix PDE page-walk-cache reload event, which ties floating-point-era labeling back into translation analysis.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/frontend.json`
Purpose: a large Power9 event table centered on frontend/dispatch/completion behavior, but also containing data-source, translation, threshold, branch, and marked-latency events. It mixes user-visible stall diagnostics with instruction-fetch and translation locality counters.

Important symbols: instruction-side translation events (`PM_IPTEG_FROM_*`), issue/dispatch/ICT-adjacent events (`PM_NTC_ISSUE_HELD_DARQ_FULL`, `PM_LSU_SRQ_FULL_CYC`, `PM_LSU_REJECT_LMQ_FULL`), completion-stall reasons (`PM_CMPLU_STALL_*`), load-source events (`PM_DATA_FROM_L3_*`, `PM_DPTEG_FROM_*`), and threshold counters (`PM_THRESH_*`). Dependencies are strong with `metrics.json`, which references many of these exact names for CPI breakdowns.

Integration role: supplies much of the raw event vocabulary needed to explain frontend starvation versus backend completion delay. It also bridges into memory-locality analysis through reload-source counters and into marked sampling through `PM_MRK_*` events.

Risks: very high semantic density; multiple families differ only by suffix (`_NO_CONFLICT`, `_MEPF`, `_DISP_CONFLICT`, `_ECO_*`), so symbol mix-ups are easy. `PM_SUSPENDED` with `EventCode: "0x0"` is a special sentinel-style entry and should not be treated like a normal PMU source counter.

Study notes: split the file mentally into four clusters: instruction-side translation, completion stalls, reload-source attribution, and marked/threshold support. That makes the naming patterns much easier to retain.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/marked.json`
Purpose: a Power9 catalog of marked-instruction and marked-load events, plus related translation, cache-source, radix page-walk-cache, and completion-stall counters. This is the main source for latency-style events used by marked sampling metrics.

Important symbols: lifecycle markers (`PM_MRK_INST`, `PM_MRK_INST_DECODED`, `..._DISP`, `..._FIN`, `..._CMPL`), marked load-source counts/latencies (`PM_MRK_DATA_FROM_*`, `..._CYC` in other files), marked translation reloads (`PM_MRK_DPTEG_FROM_*`), and marked branch/store state (`PM_MRK_BR_*`, `PM_MRK_ST*`). Dependencies are especially important with `metrics.json`, where average latency formulas divide marked cycle totals by marked counts.

Integration role: this file underpins latency estimation and source-attributed miss-cost modeling. It complements non-marked source counters from `memory.json`/`pipeline.json` by providing sampled cost, not just frequency.

Risks: some marked latency components live outside this file in `other.json` and `pipeline.json`, so studying only this file gives an incomplete marked-event map. Descriptions repeatedly note Radix-vs-HPT behavior and PDE exclusion, which matters for correct translation interpretation.

Study notes: distinguish marked count events from marked cycle events and from marked lifecycle events. The key conceptual use is “count the source” plus “count cycles for that source,” enabling derived latency metrics.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/memory.json`
Purpose: a compact Power9 memory/locality table containing bandwidth-adjacent timing, load-source counters, overflow/rewind state, and LSU reject information. Like other category files here, it is a selective slice rather than a full domain catalog.

Important symbols: data-source counters (`PM_DATA_FROM_DL2L3_SHR`, `..._DL2L3_MOD`, `..._L3`, `..._L2_*`), bookkeeping counters (`PM_NEST_REF_CLK`, `PM_RUN_SPURR`, `PM_LD_CMPL`), marked-run state (`PM_MRK_RUN_CYC`, `PM_MRK_ST_CMPL`), and reject/backpressure events (`PM_LSU_REJECT_ERAT_MISS`, `PM_LRQ_REJECT`). Dependencies are direct with `metrics.json`, especially locality and reject-rate formulas.

Integration role: provides base counters for memory locality, load completion, and some nest-clock context. It is one of the simpler raw-event sources feeding derived percentages and ratios.

Risks: this file alone does not define the full memory hierarchy vocabulary used by `metrics.json`; several needed symbols are distributed across `other.json` and `pipeline.json`. Small category size also increases the chance of assuming absence means unsupported, when it may simply be defined elsewhere.

Study notes: the visible structure is mostly “source of data reload” plus a few control counters. Pair it mentally with `metrics.json` to see which of these counters are actually operationally important.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/metrics.json`
Purpose: the derived-metric layer for Power9 perf events. It defines named formulas (`MetricExpr`) grouped by domain (`MetricGroup`) for branch prediction, CPI breakdown, cache reload locality, translation, latency, prefetch, L2 stats, and general throughput.

Important symbols/configuration: core schema fields are `MetricExpr`, `MetricName`, optional `BriefDescription`, and optional `MetricGroup`. The formulas depend heavily on event names defined across all other Power9 JSON files, and also on previously defined metric names (`dmiss_l2l3_stall_cpi`, `fxu_stall_cpi`, etc.), so ordering and name stability matter.

Integration role: this is the semantic bridge from raw counters to user-facing analysis. It converts event families into rates, ratios, locality percentages, CPI stacks, and latency estimates, including formulas that combine non-marked frequency counters with marked latency counters.

Risks: many expressions can divide by zero; some formulas reuse derived metric names, so broken dependency resolution would cascade; there are visible naming/description inconsistencies such as repeated descriptions, typo variants (`dmand`), and at least one tautological metric (`PM_LSU_DERAT_MISS / PM_LSU_DERAT_MISS` for `derat_miss_ratio`). Several formulas implicitly assume the referenced marked count is nonzero before dividing the corresponding marked-cycle total.

Study notes: the file breaks cleanly into three analytic styles: CPI decomposition, locality percentages, and latency estimation. For understanding the repository subset, this is the highest-value file because it reveals which raw counters are considered composable and meaningful.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/nest_metrics.json`
Purpose: a separate metric layer for Power9 nest/IMC/hv_24x7 style counters rather than core PMU events. It models chip/core bandwidth and frequency metrics using alternate event syntaxes such as `hv_24x7@...@` and `nest_mcs01_imc@...@`.

Important symbols/configuration: key fields are `MetricExpr`, `MetricName`, optional `MetricGroup`, `ScaleUnit`, and `AggregationMode`. The formulas aggregate memory-controller read/write dispatch counters and powerbus cycles; visible modes are `PerChip` and `PerCore`.

Integration role: this extends the perf metric system beyond per-core PMU counters into nest and memory-controller observability. It likely coexists with the core `metrics.json` layer, but uses different providers/namespaces and explicit unit scaling.

Risks: metric expressions embed escaped selector syntax and provider-specific names, so parser correctness is critical. Aggregation behavior differs per metric, and unit scales vary (`MB`, `MiB`, `GHz`, `MHz`), so consumers must not assume uniform dimensions.

Study notes: this file is best understood as “platform bandwidth/frequency metrics” rather than instruction-level performance analysis. The repeated MCS01/MCS23 patterns show how total chip bandwidth is composed from controller-port subcounters.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/other.json`
Purpose: the largest miscellaneous Power9 event inventory, containing branch-prediction internals, LSU behavior, prefetch, TM, L2/L3 machine usage, translation, marked latencies, queue occupancy, and many special-purpose counters. It is the broad fallback catalog for events not grouped elsewhere.

Important symbols: event families include branch prediction (`PM_BR_*`, `PM_TAGE_*`, `PM_BTAC_*`), translation/page walk (`PM_RADIX_PWC_*`, `PM_IPTEG_*`, `PM_DPTEG_*`, `PM_IERAT_*`, `PM_DSLB_MISS`, `PM_ISLB_MISS`), memory hierarchy and machine usage (`PM_L2_*`, `PM_L3_*`, `PM_RC_USAGE`, `PM_CO_USAGE`, `PM_SN_USAGE`), TM (`PM_TM_*`), and marked latency/source counters (`PM_MRK_*`, many with `_CYC`). Dependencies are extensive: `metrics.json` relies on many symbols here, especially marked latency numerators/denominators and branch/core counters.

Integration role: this file fills most gaps left by the narrower category files. It is effectively a shared reservoir of raw counters for locality, stall attribution, sampling, queue pressure, transactional memory, and microarchitectural state.

Risks: because it is huge and heterogeneous, accidental duplicate meaning, near-duplicate naming, and category confusion are real hazards. Some descriptions explicitly say “Doesn't occur” or indicate placeholders/special behaviors, so presence in the table does not guarantee practical usefulness. HPT-vs-Radix dual naming (`16G_1G`, `16M_2M`) also requires interpretation discipline.

Study notes: learn this file by family, not linearly. The most reusable clusters for analysis are branch prediction, L2/L3 dispatch/miss machinery, marked latency events, and translation-mode/page-walk events.

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/pipeline.json`
Purpose: a Power9 event table centered on core pipeline state, completion/dispatch stalls, marked translation support, high-level throughput counters, and some memory-source events. It provides many of the foundational counters for the CPI formulas in `metrics.json`.

Important symbols: top-level execution counters (`PM_INST_CMPL`, `PM_RUN_CYC`, `PM_RUN_INST_CMPL`, `PM_1PLUS_PPC_DISP`, `PM_FXU_FIN`, `PM_FLOP_CMPL`), completion/ICT stall reasons (`PM_CMPLU_STALL*`, `PM_ICT_NOSLOT_*`, `PM_NTC_*`), translation counters (`PM_DTLB_MISS`, `PM_TLB_MISS`, `PM_IERAT_RELOAD`, `PM_DPTEG_FROM_*`, `PM_DERAT_MISS_*`), and source/locality counters like `PM_DATA_FROM_DMEM` and `PM_DATA_FROM_RL2L3_MOD`. Dependencies are dense with `metrics.json`, which uses these as primary denominators and CPI-stack ingredients.

Integration role: this is the structural backbone for performance accounting. It defines the canonical throughput denominators and many stall categories that derived metrics normalize against `PM_RUN_INST_CMPL`.

Risks: there are placeholder entries (`PM_DUMMY1_REMOVE_ME`, `PM_DUMMY2_REMOVE_ME`) that should not be mistaken for stable events. Some event names overlap conceptually with entries elsewhere, so category membership is not unique; consumers should resolve by exact symbol, not filename. As with the rest of Power9, marked and non-marked variants must not be mixed casually.

Study notes: start here when reconstructing the CPI stack, because it contains the base cycle/instruction counters and major stall axes. Then cross-reference into `metrics.json` to see which of these raw counters are actually composed into user-facing diagnoses.
