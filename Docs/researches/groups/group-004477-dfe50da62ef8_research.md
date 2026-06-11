## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-memory.json`
- Purpose: large iMC/uncore memory-controller event table for Cascade Lake X, exposing DRAM traffic, queueing, power-state, Optane PMM, scoreboard, and per-rank/per-bank observability to `perf`.
- Important symbols/config: nearly every record is `Unit: "iMC"` and `PerPkg: "1"`, with `Counter: "0,1,2,3"` except special cases like `FIXED`. Key fields are `EventName`, `EventCode`, `UMask`, optional `MetricExpr`/`MetricName`, `ScaleUnit`, and `Experimental`.
- Dependencies/integration: this data depends on the x86 uncore PMU event parser and iMC register programming model; derived metrics explicitly reference sibling events in the same table, e.g. `UNC_M_PMM_BANDWIDTH.TOTAL`, `UNC_M_PMM_READ_LATENCY`, `power_channel_ppd`, `power_self_refresh`.
- Integration role: it is the architecture-specific catalog behind human-readable uncore event aliases such as `LLC_MISSES.MEM_READ`, queue occupancy counters, PMM bandwidth/latency metrics, and fine-grained bank/rank access selectors.
- Risks: very dense table with many `Experimental` entries and repeated templates, so bad copy/paste is a real maintenance risk. Visible inconsistencies include descriptions that do not match names in a few places, e.g. `UNC_M_PMM_RPQ_INSERTS` has a write-queue brief description, and some `WMM_TO_RMM` descriptions look swapped/repeated. Metric correctness also depends on consumers honoring `ScaleUnit`, fixed-counter handling, and cross-event references.
- Study notes: the file is organized in families:
  - DRAM CAS/ACT/PRE and major-mode behavior (`UNC_M_CAS_COUNT.*`, `UNC_M_ACT_COUNT.*`, `UNC_M_PRE_COUNT.*`, `UNC_M_MAJOR_MODES.*`).
  - Queue/latency behavior (`UNC_M_RPQ_*`, `UNC_M_WPQ_*`).
  - PMM/Optane command, queue, and bandwidth/latency metrics (`UNC_M_PMM_*`).
  - Power/throttle/self-refresh (`UNC_M_POWER_*`).
  - Near-memory/tag/scoreboard/far-memory mode diagnostics (`UNC_M_SB_*`, `UNC_M_TAGCHK.*`).
  - Extensive per-rank/per-bank read/write CAS event grids (`UNC_M_RD_CAS_RANK*.*`, `UNC_M_WR_CAS_RANK*.*`), which are mechanically generated and likely easiest to audit by pattern rather than individually.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-power.json`
- Purpose: Cascade Lake X PCU/power-controller uncore event definitions for package residency, throttling, phase shedding, and frequency-limit diagnostics.
- Important symbols/config: all entries use `Unit: "PCU"` and `PerPkg: "1"`. Most are `Experimental`. Events cover pclk wall-time (`UNC_P_CLOCKTICKS`), package C-state residency (`UNC_P_PKG_RESIDENCY_*`), frequency limit causes (`UNC_P_FREQ_*`), PROCHOT/VR hot conditions, and occupancy-style core power-state tracking (`UNC_P_POWER_STATE_OCCUPANCY.*` with `UMask` filters).
- Dependencies/integration: depends on the uncore PCU PMU programming path in `perf`; `UNC_P_CLOCKTICKS` is the key normalizer for time-based analysis, similar to iMC clockticks in the memory file.
- Integration role: provides package-level power/thermal observability to correlate CPU frequency behavior and residency with other core or uncore PMU data.
- Risks: documentation depth is uneven; several events are name-only with little semantic detail. Because almost everything is `Experimental`, users and tooling must treat stability and portability cautiously. Occupancy semantics rely on consumers understanding that counts can represent “number of cores in state,” not simple event occurrences.
- Study notes: good anchors are `UNC_P_CLOCKTICKS`, package C-state residency events, strongest upper/lower frequency limit events, and `UNC_P_TOTAL_TRANSITION_CYCLES`; the rest elaborate specific thermal or regulator paths.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/virtual-memory.json`
- Purpose: core PMU virtual-memory/TLB event definitions for Cascade Lake X, focused on DTLB/ITLB misses, page walks, EPT walks, and TLB flushes.
- Important symbols/config: events are structured by `EventCode` plus `UMask`, with `SampleAfterValue` hints for sampling defaults. `WALK_ACTIVE` variants add `CounterMask: "1"` while `WALK_PENDING` uses the same code/umask without that mask, encoding “at least one PMH busy” vs “count each busy PMH.”
- Dependencies/integration: depends on the core PMU event decoder and on perf honoring `CounterMask` and generic sampling metadata. EPT coverage is explicit via `EPT.WALK_PENDING`.
- Integration role: supplies standard perf aliases for diagnosing address-translation overhead, TLB hierarchy effectiveness (`STLB_HIT`), and flush activity.
- Risks: some semantics differ subtly despite identical `EventCode`/`UMask` pairs, so tooling or readers can misinterpret `*_WALK_ACTIVE` vs `*_WALK_PENDING`. The text also repeatedly notes Skylake-specific exclusions for EPT duration; that nuance matters when comparing walk events.
- Study notes: the file is cleanly grouped into load DTLB, store DTLB, EPT, ITLB, and flush events. The completed-walk-by-page-size variants are useful for distinguishing 4K vs huge-page behavior.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/clearwaterforest/cache.json`
- Purpose: Clearwater Forest core cache/memory-access event catalog, mixing LLC access/miss events, retired memory uops, PEBS load-latency threshold events, and offcore response request classes.
- Important symbols/config: generic counters are mostly `0..7`, but some latency events are restricted to `0,1`. `MEM_UOPS_RETIRED.LOAD_LATENCY_GT_*` entries all share `EventCode: 0xd0`, `UMask: 0x5`, and program `MSRIndex: 0x3F6` with threshold-specific `MSRValue`. `OCR.*` events additionally program offcore-response MSRs `0x1a6,0x1a7`.
- Dependencies/integration: depends on perf support for auxiliary MSR programming, PEBS-tagged load-latency measurement, and offcore response filtering. Public descriptions mention PDIST counter availability, which is an extra hardware constraint beyond the listed counter numbers.
- Integration role: defines the higher-value cache/memory events users expect for core-side memory analysis: LLC miss/reference rates, load/store retirement, latency-threshold histograms, and offcore demand request accounting.
- Risks: these entries are configuration-heavy; wrong MSR programming would silently change meaning. Counter availability is not uniform, so generic schedulers must respect the narrower PEBS/PDIST constraints. `MEM_UOPS_RETIRED.STORE_LATENCY` is described as equivalent to `ALL_STORES`, so the name suggests more precision than the visible semantics provide.
- Study notes: split the file into three mechanisms:
  - simple architectural cache events (`LONGEST_LAT_CACHE.*`);
  - PEBS-retired memory uops with programmable latency threshold;
  - offcore response request classifiers (`OCR.*`) that rely on extra MSR filters.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/clearwaterforest/counter.json`
- Purpose: minimal PMU capability descriptor for Clearwater Forest core counters.
- Important symbols/config: `Unit: "core"`, `CountersNumFixed: "3"`, `CountersNumGeneric: "39"`.
- Dependencies/integration: consumed by perf’s PMU-events metadata layer to know how many fixed and programmable counters exist for this CPU model.
- Integration role: informs scheduling/validation of event groups and explains why later files reference fixed counters and high-numbered topdown counters.
- Risks: tiny but foundational; if these counts are wrong, event scheduling and fixed-counter alias mapping will be wrong across the whole model.
- Study notes: this file explains the fixed-counter references in `pipeline.json` and the unusually large generic-counter budget.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/clearwaterforest/frontend.json`
- Purpose: small Clearwater Forest frontend file exposing instruction-cache line access and miss events.
- Important symbols/config: both events use `EventCode: 0x80`; `ICACHE.ACCESSES` uses `UMask: 0x3`, while `ICACHE.MISSES` uses `UMask: 0x2`.
- Dependencies/integration: standard core PMU event parsing only; no MSR side configuration is shown.
- Integration role: provides lightweight frontend visibility for code-stream/cacheline fetch behavior, likely complementing broader pipeline/topdown analysis elsewhere.
- Risks: sparse coverage; this file alone does not describe more advanced frontend stall mechanisms, so users may overread these as complete frontend diagnostics.
- Study notes: `ICACHE.MISSES` appears to be a subset of `ICACHE.ACCESSES`; this file is straightforward and likely intended as a minimal frontend starter set.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/clearwaterforest/memory.json`
- Purpose: Clearwater Forest offcore memory request events specifically for demand data reads and RFOs that miss the L3.
- Important symbols/config: both entries use `EventCode: 0xB7`, `UMask: 0x1`, and offcore-response MSR programming via `MSRIndex: 0x1a6,0x1a7`, with long `MSRValue` filters distinguishing demand-data-read vs RFO miss classes.
- Dependencies/integration: relies on offcore-response MSR filtering support, same mechanism as `OCR.*` entries in `cache.json`.
- Integration role: narrower specialization of offcore events for L3-miss memory traffic, likely used for memory-bandwidth and miss-source studies.
- Risks: the semantics are almost entirely encoded in opaque MSR filter values, so maintenance requires matching those values to hardware documentation. PDIST availability is again narrower than the displayed counter range suggests.
- Study notes: this is effectively an offcore-response extension file; compare its `MSRValue` filters with the more general `OCR.*.ANY_RESPONSE` events in `cache.json`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/clearwaterforest/pipeline.json`
- Purpose: Clearwater Forest pipeline/core execution baseline events: retired branches, branch mispredicts, clocks, instructions retired, and topdown slots.
- Important symbols/config: mixes programmable events (`BR_*`, `CPU_CLK_UNHALTED.*_P`, `INST_RETIRED.ANY_P`) with fixed-counter aliases (`INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `CPU_CLK_UNHALTED.REF_TSC`) and dedicated topdown counters (`36`, `37`, `38`). Alias relationships are stated explicitly for `CPU_CLK_UNHALTED.CORE_P`/`THREAD_P` and `TOPDOWN_BE_BOUND.ALL`/`ALL_P`.
- Dependencies/integration: depends on fixed counter numbering and the extended counter inventory from `counter.json`. Topdown events assume perf understands the special fixed topdown slot counters.
- Integration role: this is the central “baseline measurement” file for IPC, branch quality, time normalization, and topdown methodology on Clearwater Forest.
- Risks: alias-heavy naming can confuse users if they assume distinct hardware events. The mix of “Fixed counter N”, numeric counter IDs like `36`, and generic `0..7` means consumers must handle multiple counter classes correctly.
- Study notes: start with `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.*`, and branch events, then map the topdown entries as slot-accounting views rather than ordinary occurrence counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/clearwaterforest/virtual-memory.json`
- Purpose: minimal Clearwater Forest virtual-memory file exposing completed page walks for load, store, and instruction TLB misses.
- Important symbols/config: three events only, each on counters `0..7`, using the same classic x86 encodings as older cores: `0x08/0xe` for DTLB load walks, `0x49/0xe` for DTLB store walks, and `0x85/0xe` for ITLB walks.
- Dependencies/integration: standard core PMU parsing; no auxiliary MSRs or counter masks are needed here.
- Integration role: provides a trimmed VM/TLB view for this platform, enough to measure total completed walks by access type without the richer breakdowns seen in the Cascade Lake X file.
- Risks: intentionally sparse; there is no STLB-hit, active/pending, huge-page split, or flush visibility in the visible file, so analyses needing that detail must come from elsewhere.
- Study notes: this file looks like a reduced subset of the older virtual-memory taxonomy, preserving only the high-signal completed-walk counters.
