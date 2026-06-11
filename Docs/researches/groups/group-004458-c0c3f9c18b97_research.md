## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/cache.json`
- Purpose: declarative Alder Lake cache/memory-hierarchy PMU catalog, covering L1D/L2/LLC behavior, offcore traffic, memory-retired loads/stores, software prefetch, and OCR/offcore response filters.
- Important symbols/configuration: records are keyed by `EventName` plus `Unit`; common fields are `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and optional modifiers like `CounterMask`, `EdgeDetect`, `Invert`, `Deprecated`, `Errata`, `Data_LA`, `MSRIndex`, and `MSRValue`. `cpu_core` and `cpu_atom` frequently define the same logical event name differently.
- Dependencies: depends on the shared pmu-events JSON schema implied by sibling files; OCR events additionally depend on exact offcore filter programming via `MSRIndex`/`MSRValue`, and some latency/load events depend on `Data_LA` precise address support.
- Integration role: this is one of the main event-definition sources for Alder Lake profiling. It mixes architectural-style events (`LONGEST_LAT_CACHE.*`, `MEM_*`) with model-specific offcore/OCR encodings and alias/deprecation glue.
- Risks: `EventName` collisions across `cpu_core` and `cpu_atom` mean consumers must key on `Unit`, not name alone. Deprecated aliases (`L1D_PEND_MISS.L2_STALL`, `OFFCORE_REQUESTS_OUTSTANDING.ALL_DATA_RD`) and duplicate semantics (`L2_REQUEST.*` vs `L2_RQSTS.*`) can skew metric selection. OCR entries with identical names but different `EventCode`/MSR payloads are easy to mishandle. Some descriptions show copy/paste inconsistencies (`XSNP_FWD`/`XSNP_HITM` sharing wording).
- Study notes: the file groups naturally into L1D pending/replacement events, L2 request/evict events, retired memory-source attribution, offcore request counts/outstanding cycles, and OCR response-qualified events. `SampleAfterValue` tends to be lower for rarer events and higher for hot-path counters, which hints at intended sampling cadence.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/floating-point.json`
- Purpose: floating-point execution/retirement catalog for Alder Lake, covering divider activity, FP assists, port/vector dispatch, and FLOP-style retired instruction accounting.
- Important symbols/configuration: notable families are `ARITH.FPDIV_*`, `ASSISTS.*`, `FP_ARITH_DISPATCHED.*`, `FP_ARITH_INST_RETIRED.*`, `MACHINE_CLEARS.FP_ASSIST`, and `UOPS_RETIRED.FPDIV`. Core-side retired arithmetic events are heavily width/type-specific (`SCALAR_*`, `128B_*`, `256B_*`, `VECTOR`, `4_FLOPS`).
- Dependencies: core retirement events rely on exact MXCSR operating mode as stated repeatedly in `PublicDescription` (`DAZ` and `FTZ` must be set). Atom/core divergence is substantial: atom uses `0xcd`/`0xc2` families while core uses `0xb0`/`0xc7`/`0xc1`.
- Integration role: this file supplies the raw events needed to build floating-point utilization and FLOP metrics, especially for top-down or HPC-style analysis.
- Risks: there are many aliases (`PORT_0` vs `V0`, etc.), and some counters represent instructions while descriptions translate them into operations/FLOPs, so consumers must not conflate instruction count with arithmetic work. Mixed atom/core definitions under shared conceptual names require unit-aware selection.
- Study notes: split the file into three layers: execution occupancy (`ARITH.*`), exception/assist signals (`ASSISTS.*`, `MACHINE_CLEARS.FP_ASSIST`), and retirement-volume/FLOP accounting (`FP_ARITH_INST_RETIRED.*`). The retired families are the most semantically rich and easiest to misread.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/frontend.json`
- Purpose: frontend fetch/decode/IDQ/DSB/MITE event catalog for Alder Lake, describing branch resteers, decode stalls, icache pressure, and precise retired indicators of frontend starvation.
- Important symbols/configuration: key families are `BACLEARS.*`, `DECODE.*`, `DSB2MITE_SWITCHES.*`, `FRONTEND_RETIRED.*`, `ICACHE*`, `IDQ.*`, and `IDQ_UOPS_NOT_DELIVERED.*`/`IDQ_BUBBLES.*`. Precise retired events are parameterized with `MSRIndex: 0x3F7` and specific `MSRValue` thresholds/filters.
- Dependencies: `FRONTEND_RETIRED.*` depends on programmable filter MSRs, and core-only IDQ metrics depend on mask semantics like `CounterMask`, `Invert`, and `EdgeDetect`. Atom/frontend and core/frontend coverage are different rather than parallel.
- Integration role: this file provides the raw signals behind fetch-bandwidth and fetch-latency analyses, especially DSB vs MITE behavior and instruction-cache/TLB miss attribution.
- Risks: several event pairs are aliases under different names (`IDQ_BUBBLES.*` and `IDQ_UOPS_NOT_DELIVERED.*`), so naive aggregation can double-count. `FRONTEND_RETIRED.LATENCY_GE_*` events are post-stall retired-instruction markers, not direct cycle counters. Mixed “stall cycles” and “retired instructions that saw a stall” semantics need careful separation.
- Study notes: the file is easiest to read as four blocks: branch resteer (`BACLEARS`), decode-path source selection (`DSB/MITE/MS/IDQ`), cache/TLB stall causes (`ICACHE*`, `FRONTEND_RETIRED.*MISS`), and bubble/not-delivered accounting (`IDQ_*`). The `MSRValue` progression in `LATENCY_GE_*` shows threshold encoding rather than separate hardware events.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/memory.json`
- Purpose: memory-latency and demand-load stall catalog, with both atom-side retirement-head stall events and core-side demand-load/memory-activity plus OCR DRAM/L3-miss filters.
- Important symbols/configuration: atom-side `LD_HEAD.*` explains retirement blockage categories; core-side `MEMORY_ACTIVITY.*`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `MEM_TRANS_RETIRED.STORE_SAMPLE`, `OCR.*.(DRAM|L3_MISS)`, and `OFFCORE_REQUESTS*.L3_MISS_DEMAND_DATA_RD` target deeper latency attribution.
- Dependencies: precise latency sampling depends on `Data_LA` and `MSRIndex/MSRValue` threshold programming. OCR events again rely on offcore response filter MSRs, with different encodings for `cpu_atom` vs `cpu_core`.
- Integration role: this file narrows from generic cache events into latency-sensitive memory diagnosis: where a load stalled, whether it reached DRAM, and whether it missed L3.
- Risks: there is semantic overlap with `cache.json` and `pipeline.json` (`CYCLE_ACTIVITY.*` appears elsewhere), so consumers must know which file supplied the chosen definition. `L3_MISS_LOCAL` is explicitly an alias, not a distinct locality-qualified event. Threshold events count sampled loads above a bound, not exact latency histograms.
- Study notes: the file splits cleanly into atom retirement-head stalls, machine-clear ordering, core demand-load stall counters, sampled load-latency thresholds, and OCR/offcore DRAM-vs-L3-miss filters. The threshold ladder `4..1024` cycles is useful for building coarse cumulative latency curves.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/metricgroups.json`
- Purpose: string-to-description map for metric group names used in the Alder Lake PMU metrics hierarchy.
- Important symbols/configuration: keys include broad user-facing groups (`Backend`, `Frontend`, `MemoryBound`, `Flops`), top-down hierarchy levels (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), and many fine-grained `tma_*_group` categories.
- Dependencies: no event encodings here; it depends entirely on external metric definitions using these names consistently.
- Integration role: this is metadata for grouping and labeling metrics, not for programming counters. It likely drives presentation, filtering, or grouping in perf metric output.
- Risks: naming is intentionally redundant and mixed-case (`MemoryBW` and `Memory_BW`, `MachineClears` and `Machine_Clears`, `TopdownL*` and `tma_L*_group`). Consumers should treat keys literally and avoid normalization that could collapse distinct names.
- Study notes: the file documents taxonomy more than behavior. The most meaningful split is between generic umbrella labels and the `tma_*` family, which encodes the top-down microarchitecture analysis structure and issue-oriented subgroups.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/other.json`
- Purpose: miscellaneous Alder Lake PMU definitions that do not fit cache/frontend/pipeline buckets, including assists, power-license signals, streaming-store OCR filters, and uncore queue saturation.
- Important symbols/configuration: `ASSISTS.HARDWARE` and `ASSISTS.PAGE_FAULT` extend assist coverage beyond FP; `CORE_POWER.LICENSE_*` expose power-license states; `OCR.*STREAMING_WR*` define response-qualified streaming-store filters via MSR payloads; `XQ.FULL_CYCLES` tracks request queue backpressure.
- Dependencies: OCR entries again depend on offcore response filter MSRs. `LBR_INSERTS.ANY` is marked deprecated in favor of `MISC_RETIRED.LBR_INSERTS`, so LBR accounting also depends on branch-recording enablement described in related descriptions elsewhere.
- Integration role: this file fills gaps needed for specialized studies such as assist-heavy workloads, streaming stores, or queue pressure that are not captured by the main thematic files.
- Risks: small file, but semantics are heterogeneous; grouping these events together can hide that some are core execution signals while others are offcore/OCR filters. Deprecated LBR aliasing can cause duplicate exposure.
- Study notes: the practical clusters are assists, branch-record/LBR bookkeeping, streaming-store OCR filters, and queue saturation. `CORE_POWER.LICENSE_*` stands out as opaque without external architectural documentation.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/pipeline.json`
- Purpose: broad execution-pipeline catalog for Alder Lake, spanning divider activity, branches, clocks, cycle activity, execution-port utilization, retirement, machine clears, top-down slots, and dispatch/issue/retire uop accounting.
- Important symbols/configuration: major families are `ARITH.*`, `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`, `CPU_CLK_UNHALTED.*`, `CYCLE_ACTIVITY.*`, `EXE_ACTIVITY.*`, `INST_RETIRED.*`, `INT_MISC.*`, `INT_VEC_RETIRED.*`, `LSD.*`, `MACHINE_CLEARS.*`, `RESOURCE_STALLS.*`, `TOPDOWN.*`, `TOPDOWN_*`, `UOPS_*`. Fixed counters appear explicitly for `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD/REF_TSC`, and `TOPDOWN.SLOTS`.
- Dependencies: hybrid support is pervasive: atom and core often share names but not encodings. Top-down events depend on using the right denominator (`TOPDOWN.SLOTS`/`SLOTS_P`) and the right fixed/programmed counter choice. Some precise or filtered events use `MSRIndex: 0x3F7`.
- Integration role: this is the backbone PMU file for generic profiling and top-down analysis. It provides the canonical architectural and model-specific events most higher-level metrics will reference.
- Risks: this file contains many aliases and deprecations, including renamed divider events, renamed `RS_EMPTY.*`, and overlapping branch nomenclature. Multiple semantic layers coexist: clocks, instructions, uops, slots, and stalls should not be mixed casually. Atom-side `TOPDOWN_*` events are slot-oriented issue counters, while core-side `TOPDOWN.*` uses slot counters aligned to the architectural TMA model.
- Study notes: treat it as several subfiles in one: branch behavior, clock/timing base events, memory/execution stall activity, frontend-loop machinery (`LSD`), machine-clear/recovery signals, top-down slot accounting, and uop flow (`issued`/`executed`/`retired`/`dispatched`). For analysis work, establish denominators first: `CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`, `TOPDOWN.SLOTS`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/uncore-interconnect.json`
- Purpose: uncore interconnect/arbiter event catalog for package-wide request tracking and occupancy.
- Important symbols/configuration: units are `ARB`, events focus on request counts and occupancy (`UNC_ARB_TRK_REQUESTS.*`, `UNC_ARB_TRK_OCCUPANCY.*`, `UNC_ARB_REQ_TRK_*`, `UNC_ARB_COH_TRK_REQUESTS.ALL`, `UNC_ARB_DAT_OCCUPANCY.*`). `PerPkg: 1` marks package-scoped counting.
- Dependencies: these definitions rely on uncore PMU support rather than core PMU units. Some entries are flagged `Experimental`, and several are aliases or deprecations pointing to renamed forms.
- Integration role: this file is the interconnect-side complement to core offcore counters, exposing request traffic and in-flight occupancy in the arbiter/request tracker.
- Risks: aliasing is dense (`REQ_TRK_*` vs `TRK_*`), and deprecated names remain present. Occupancy events are per-cycle accumulators, while request events are transaction counts; mixing them without normalization will mislead latency estimates.
- Study notes: the file is small but conceptually important: it distinguishes “how many requests happened” from “how long requests remained resident.” `PerPkg` means aggregation scope differs from most core-unit files.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/uncore-memory.json`
- Purpose: package-level memory-controller PMU catalog for DRAM traffic, page behavior, ACT/CAS/PRE commands, VC traffic, and free-running MC0/MC1 read/write counters.
- Important symbols/configuration: two styles coexist. Free-running counters use units `imc_free_running_0` and `imc_free_running_1` with fixed `EventCode: 0xff`; programmable iMC events use unit `iMC` with command/page/request names like `UNC_M_CAS_COUNT_RD`, `UNC_M_DRAM_PAGE_HIT_RD`, `UNC_M_PRE_COUNT_PAGE_MISS`, `UNC_M_VC0_REQUESTS_RD`. All entries are `PerPkg: 1`.
- Dependencies: depends on uncore memory-controller PMUs and on correct unit selection per controller style. Free-running counters are controller-specific (`MC0`, `MC1`), while `iMC` entries look more generic across controller instances/counters.
- Integration role: this file is the DRAM-facing layer for bandwidth and row-buffer behavior, complementing core-side latency/miss counters with actual controller activity.
- Risks: free-running counters and programmable counters may expose related but not identical views of traffic; readers must not assume interchangeability. Event names imply “sum of all channels” for MC0/MC1 freerun counters, so channel granularity is absent here. Some descriptions are terse and require understanding DRAM command semantics.
- Study notes: separate the file into bandwidth counters (`RDCAS/WRCAS`), command counters (`ACT/CAS/PRE`), row-buffer locality (`PAGE_HIT/EMPTY/MISS`), thermal state, and VC/prefetch request sources. This is the best file here for deriving read/write bandwidth and page-hit efficiency.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/uncore-other.json`
- Purpose: minimal uncore miscellaneous catalog containing only a package-level clock source.
- Important symbols/configuration: `UNC_CLOCK.SOCKET` uses unit `CLOCK`, `Counter: FIXED`, `EventCode: 0xff`, and `PerPkg: 1`.
- Dependencies: depends on the uncore clock PMU block rather than programmable core counters.
- Integration role: provides a package-scope time base for uncore measurements, likely useful as a denominator for uncore ratios and utilization.
- Risks: with only one event, misuse mainly comes from comparing this package-wide clock directly against per-core counts without scope normalization.
- Study notes: this file is structurally simple but important analytically: uncore bandwidth or occupancy counters usually need a stable package-clock denominator, and this is the visible source for that.
