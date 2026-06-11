## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-io.json`
- Purpose: declarative PMU event table for Sierra Forest uncore IIO (`Unit: "IIO"`), exposing PCIe/IOMMU/request-queue telemetry to `perf` through named aliases and raw encodings.
- Important symbols/configuration: event families are `UNC_IIO_CLOCKTICKS`, completion-buffer insert/occupancy (`0xC2`, `0xD5`), CPU-to-device and device-to-CPU data/transaction traffic (`0xC0`, `0x83`, `0xC1`, `0x84`), IOMMU events (`0x40`..`0x43`), outstanding-request occupancy (`0x88`, `0xC5`), and target classification (`0x8e`). Common selectors are `EventCode`, `UMask`, `PortMask`, `FCMask`, `Counter`, `PerPkg`.
- Dependencies: relies on perf’s JSON PMU schema and on the IIO PMU supporting extra qualifiers such as `PortMask` and `FCMask`; some events also depend on alias/deprecation handling (`UNC_IIO_NUM_OUSTANDING_REQ_FROM_CPU.TO_IO` vs deprecated misspelled alias).
- Integration role: maps hardware register encodings into user-facing names, often with `ALL_PARTS` plus per-port `PART0`..`PART7` variants, so higher-level perf tooling can aggregate or isolate individual IIO partitions.
- Risks: heavy repetition makes copy/paste drift likely; there is already a spelling inconsistency in deprecated `UNC_IIO_NUM_OUSTANDING_REQ_FROM_CPU.TO_IO`; some families mix `Experimental` coverage inconsistently; port mask literals vary in width (`0x02` vs `0x002`), which is harmless for JSON strings but can complicate audits.
- Study notes: distinguish direction carefully: `REQ_BY_CPU` means CPU-initiated traffic to cards/MMIO, `REQ_OF_CPU` means card-originated traffic toward CPU/DRAM; occupancy-style events are limited to counters `2,3` or `0,1` depending on hardware support, which matters when composing event groups.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-memory.json`
- Purpose: Sierra Forest integrated memory controller (`Unit: "IMC"`) event catalog covering DRAM command activity, queueing, throttling, self-refresh, and power-management observability.
- Important symbols/configuration: core families include activate/precharge counts (`UNC_M_ACT_COUNT.*`, `UNC_M_PRE_COUNT.*`), CAS counts split by subchannel (`SCH0`/`SCH1`) and access type, clocks (`UNC_M_CLOCKTICKS`, `UNC_M_HCLOCKTICKS`), RPQ/WPQ inserts and occupancies, read-buffer inserts/occupancies, powerdown/self-refresh, MR4 thermal signals, and throttle state counters. Most use `EventCode`+`UMask`; occupancies often omit `UMask`, implying fixed raw encodings.
- Dependencies: depends on perf understanding uncore IMC `PerPkg` events and the naming scheme for subchannels, pseudochannels, DIMMs, slots, and ranks.
- Integration role: provides the memory-controller side of perf’s uncore model, enabling bandwidth/latency/thermal studies and fine-grained queue pressure analysis at subchannel or pseudochannel scope.
- Risks: several descriptions are vague or placeholder-like (`PGT`, `UNC_M_POWER_THROTTLE_CYCLES.BW_SLOT*`), so semantic confidence depends on external hardware docs; many `Experimental` flags indicate possible instability; occupancy events without explicit `UMask` must stay aligned with parser expectations.
- Study notes: the file is structured around hierarchy names embedded in `EventName`: `SCHx`, `PCHx`, `DIMMx`, `RANKx`, `SLOTx`; RPQ/WPQ entries are a good signal for controller ingress pressure, while CAS/ACT/PRE combinations are the basis for page-hit/page-miss reasoning.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-power.json`
- Purpose: Sierra Forest package control unit (`Unit: "PCU"`) event list for package-level clocking, throttling, residency, and power-state occupancy.
- Important symbols/configuration: `UNC_P_CLOCKTICKS` is the wall-time baseline; `UNC_P_FREQ_MAX_LIMIT_THERMAL_CYCLES`, `UNC_P_FREQ_MAX_POWER_CYCLES`, and `UNC_P_FREQ_TRANS_CYCLES` cover frequency limiting/transition overhead; package C-state residency is exposed for `C2E` and `C6`; occupancy events track number of cores in `C0/C3/C6`; `PROCHOT` events separate external vs internal throttling sources.
- Dependencies: depends on perf’s PCU uncore PMU handling and on `PerPkg` semantics, since all events are package-scoped rather than per-core.
- Integration role: complements core PMU metrics with package power-management state, letting tools correlate throughput drops with thermal/power caps or idle-state residency.
- Risks: sparse coverage compared with other uncore files means missing states/features may exist elsewhere; many entries are `Experimental`, so downstream metric formulas should avoid assuming long-term ABI stability.
- Study notes: `CLOCKTICKS` is the denominator event here; occupancy events count “number of cores in state” over time rather than state transitions, while residency events count package cycles in that state.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/virtual-memory.json`
- Purpose: core PMU event definitions for Sierra Forest TLB and page-walk behavior.
- Important symbols/configuration: load/store/instruction-side TLB families are `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, and `ITLB_MISSES`, each split into `STLB_HIT`, `WALK_COMPLETED`, page-size-specific completions, and `WALK_PENDING`; `LD_HEAD.DTLB_MISS_AT_RET` adds a retirement-stall symptom event. All use generic counters `0-7` and `SampleAfterValue` hints.
- Dependencies: depends on standard core PMU fields (`EventCode`, `UMask`, optional `PublicDescription`) rather than uncore-only qualifiers.
- Integration role: provides the translation-side events used by perf for VM/TLB profiling and by higher-level analyses that separate second-level TLB hits from full page walks.
- Risks: `DTLB_STORE_MISSES.WALK_COMPLETED` description says “to a 1G page” while its `UMask` (`0xe`) matches the aggregate completed-walk pattern used elsewhere, suggesting a likely description error; sample periods are not uniform across all entries.
- Study notes: `WALK_PENDING` is occupancy-over-cycles, not count-of-walks; size-specific completion events are the cleanest way to distinguish 4K vs huge-page behavior without relying on derived subtraction.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/cache.json`
- Purpose: Silvermont core cache/memory-response event table, including generic cache events, retired memory uops, RehabQ/store-forwarding diagnostics, and extensive offcore-response encodings.
- Important symbols/configuration: core cache pressure is exposed through `CORE_REJECT_L2Q`, `L2_REJECT_XQ`, `LONGEST_LAT_CACHE.*`; retired memory ops via `MEM_UOPS_RETIRED.*`; offcore filters use `OFFCORE_RESPONSE` with mandatory `MSRIndex`/`MSRValue`; replay/reissue behavior is tracked by `REHABQ.*`. Some events are PEBS-capable.
- Dependencies: strongly depends on perf supporting model-specific offcore programming via paired MSRs (`0x1a6,0x1a7`) plus event `0xB7`; also depends on PEBS support for marked events.
- Integration role: this is the richest Silvermont data-source file for cache hierarchy and external response attribution, letting perf map high-level cache misses to concrete snoop/offcore response classes.
- Risks: offcore-response correctness is fragile because semantics are split across `EventCode`, `UMask`, and `MSRValue`; any typo silently changes the monitored transaction set. The file also mixes generic aliases and highly specific derived aliases, so duplication must stay consistent.
- Study notes: treat `OFFCORE_RESPONSE.*.OUTSTANDING` as occupancy-style events and `*.ANY_RESPONSE`/`*.L2_MISS.*` as transaction counts; `MEM_UOPS_RETIRED.*` and `REHABQ.*` are useful cross-checks for load/store pathologies that do not require offcore MSR programming.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/counter.json`
- Purpose: minimal PMU capability descriptor for Silvermont core counters.
- Important symbols/configuration: declares `Unit: "core"`, `CountersNumFixed: "4"`, and `CountersNumGeneric: "2"`.
- Dependencies: consumed by perf’s PMU metadata path rather than event alias resolution; downstream tooling can use it for scheduling constraints.
- Integration role: defines the hardware counter budget for the Silvermont model, informing multiplexing and fixed-counter event assignment.
- Risks: this file is tiny but high impact; any wrong counter count would distort event grouping feasibility.
- Study notes: fixed counter count of 4 matches the presence of fixed-event aliases elsewhere in the Silvermont set.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/floating-point.json`
- Purpose: Silvermont floating-point-specific event subset.
- Important symbols/configuration: only `MACHINE_CLEARS.FP_ASSIST` is defined, using `EventCode 0xC3` and `UMask 0x4`.
- Dependencies: shares the broader `MACHINE_CLEARS` event family with other Silvermont files; relies on standard core PMU parsing.
- Integration role: isolates FP-assist-induced pipeline clears into the floating-point category while the umbrella `MACHINE_CLEARS.ALL` lives elsewhere.
- Risks: category split across files means consumers or maintainers must remember that related `MACHINE_CLEARS` variants are distributed, not centralized.
- Study notes: this is a specialization alias rather than a separate hardware mechanism; compare with `memory.json` and `pipeline.json` machine-clear variants for the full picture.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/frontend.json`
- Purpose: Silvermont front-end event set covering branch-address resteers, decode restrictions, I-cache behavior, and MSROM entry.
- Important symbols/configuration: `BACLEARS.*`, `DECODE_RESTRICTION.PREDECODE_WRONG`, `ICACHE.*`, and `MS_DECODED.MS_ENTRY` are the key symbols; all use counters `0,1` and sampling defaults.
- Dependencies: standard core PMU JSON fields only; semantic overlap exists with `other.json` (`FETCH_STALL`) and `pipeline.json` (`NO_ALLOC_CYCLES.NOT_DELIVERED`).
- Integration role: supplies fetch/decode-path observability needed to classify front-end bottlenecks on Silvermont.
- Risks: `FETCH_STALL.ICACHE_FILL_PENDING_CYCLES` is not here even though it is front-end related; it is placed in `cache.json`, so category boundaries are non-obvious. Public descriptions also include some duplicated or slightly malformed text.
- Study notes: `BACLEARS` is about front-end resteer corrections, not retired branch mispredictions; `MS_DECODED.MS_ENTRY` is a good proxy for microcoded instructions, assists, or faults reaching the MSROM path.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/memory.json`
- Purpose: Silvermont memory-category fragment for pipeline clears due to memory ordering.
- Important symbols/configuration: single event `MACHINE_CLEARS.MEMORY_ORDERING` with `EventCode 0xC3`, `UMask 0x2`.
- Dependencies: part of the shared `MACHINE_CLEARS` event family used across Silvermont JSON files.
- Integration role: provides a categorized alias for one concrete machine-clear cause relevant to memory consistency/order violations.
- Risks: like the floating-point file, the one-event scope means users need cross-file context to understand the full `MACHINE_CLEARS` family.
- Study notes: compare against `MACHINE_CLEARS.ALL`, `SMC`, and `FP_ASSIST` to separate specific causes from total clear count.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/other.json`
- Purpose: miscellaneous Silvermont front-end stall events that do not fit the narrower category splits.
- Important symbols/configuration: `FETCH_STALL.ALL` and `FETCH_STALL.ITLB_FILL_PENDING_CYCLES`, both under `EventCode 0x86` with different `UMask` values.
- Dependencies: overlaps semantically with `frontend.json` and `virtual-memory.json`; standard core PMU schema only.
- Integration role: exposes top-level fetch-stall attribution so perf can separate “any fetch starvation” from ITLB-specific starvation.
- Risks: file naming is broad, but contents are narrow; related `FETCH_STALL.ICACHE_FILL_PENDING_CYCLES` lives in `cache.json`, so event discovery by category is fragmented.
- Study notes: these events count stall cycles, not miss counts; pair with `ICACHE.MISSES` or `PAGE_WALKS.I_SIDE_*` to move from symptom to cause.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/pipeline.json`
- Purpose: main Silvermont pipeline/retirement/control-flow event set, spanning retired branches, mispredictions, clocks, machine clears, allocation stalls, RS pressure, and retired uops.
- Important symbols/configuration: branch families `BR_INST_RETIRED.*` and `BR_MISP_RETIRED.*`; fixed/programmed clock and instruction events (`CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`); pipeline disruption events (`MACHINE_CLEARS.*`, `NO_ALLOC_CYCLES.*`, `RS_FULL_STALL.*`); `UOPS_RETIRED.*`. Several events are PEBS-capable, and fixed-counter aliases explicitly name fixed counters 1-3.
- Dependencies: depends on both generic programmable counters and fixed counters declared in `counter.json`; PEBS handling is required for events carrying `PEBS`.
- Integration role: this file anchors most top-level performance analysis on Silvermont, supplying denominators and broad pipeline symptom events used in metric formulas.
- Risks: some public descriptions are truncated or duplicated, especially in `NO_ALLOC_CYCLES.MISPREDICTS` and fixed-clock text; PEBS field values vary (`1`, `2`) and must match perf’s expectations. Because this file mixes architected and model-specific events, portability assumptions are risky.
- Study notes: fixed-counter aliases are convenience names, while `*_P` variants are programmable equivalents; `NO_ALLOC_CYCLES.NOT_DELIVERED` is the front-end starvation signal, and `RS_FULL_STALL.*` captures back-end allocation blockage.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/virtual-memory.json`
- Purpose: Silvermont virtual-memory/TLB event set focused on retired DTLB-miss loads and page-walk counts/durations.
- Important symbols/configuration: `MEM_UOPS_RETIRED.DTLB_MISS_LOADS` plus the `PAGE_WALKS.*` family, where `UMask` selects D-side, I-side, combined cycles, or edge-detected walk counts. `EdgeDetect: "1"` marks count-of-walk transitions rather than occupancy.
- Dependencies: standard core PMU parsing plus support for edge-detect qualifiers.
- Integration role: complements the generic fetch/memory stall events with direct TLB walk observability for Silvermont.
- Risks: `PAGE_WALKS.*` count semantics are subtle because edge-detected variants count starts/completions while non-edge variants count active cycles; misuse can produce invalid “average walk latency” calculations.
- Study notes: `PAGE_WALKS.CYCLES / PAGE_WALKS.WALKS` is the obvious derived latency estimate; D-side vs I-side splits make it possible to separate data-translation pressure from instruction-fetch translation pressure.
