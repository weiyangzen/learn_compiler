## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/cache.json`
- Purpose: core-cache PMU event catalog for Elkhart Lake, covering L1/L2/LLC activity, memory-bound stalls, retired memory uops, and a large offcore-response (`OCR.*`) matrix.
- Important symbols/configuration: common schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`; some events add `PEBS`, `Data_LA`, `MSRIndex`, and `MSRValue` for precise sampling and offcore filter programming. `counter` availability is consistently `0,1,2,3`.
- Notable families: `L2_REQUEST.*`, `LONGEST_LAT_CACHE.*`, `MEM_BOUND_STALLS.*`, `MEM_LOAD_UOPS_RETIRED.*`, `MEM_UOPS_RETIRED.*`, and many `OCR.*` variants that split by request type and snoop outcome. Several `OCR.DEMAND_DATA_RD.*` names are explicitly marked `Deprecated` in favor of `OCR.DEMAND_DATA_AND_L1PF_RD.*`.
- Dependencies/integration: this file depends on the perf PMU-events JSON schema and on model-specific offcore-response programming via `MSRIndex`/`MSRValue`. It also integrates with metrics in `ehl-metrics.json` through shared event names like `LONGEST_LAT_CACHE.MISS`.
- Risks: the file is dense and alias-heavy, so consumers must preserve exact names and deprecation handling. Offcore events are easy to mis-handle because they require extra MSR programming, and the schema mixes plain events with latency-style “OUTSTANDING” counters.
- Study notes: Elkhart Lake cache analysis here is split between direct cache events and offcore response filters. The deprecated/new-name pairs show a naming migration from demand-only views to combined demand-plus-prefetch views.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/counter.json`
- Purpose: declares PMU counter topology for Elkhart Lake core events.
- Important symbols/configuration: one `Unit` entry, `core`, with `CountersNumFixed: 3` and `CountersNumGeneric: 4`.
- Dependencies/integration: this is configuration metadata consumed alongside event files to validate which counters a tool may schedule events onto.
- Risks: any mismatch between this topology and event definitions would cause scheduling or multiplexing errors; fixed vs generic availability matters because some events in `pipeline.json` are explicitly fixed-counter aliases.
- Study notes: this file is intentionally small but important because it bounds the feasible concurrency of event collection for the entire Elkhart Lake directory.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/ehl-metrics.json`
- Purpose: derived metric definitions for Elkhart Lake, expressed as formulas over PMU events and MSRs.
- Important symbols/configuration: each entry has `MetricName`, `MetricExpr`, and `BriefDescription`. Metrics include `IPC`, `CPI`, `CLKS`, branch-efficiency ratios, bandwidth (`L3_Cache_Fill_BW`), utilization, average frequency, and kernel-cycle share.
- Dependencies/integration: formulas depend directly on events such as `INST_RETIRED.ANY`, `cycles`, `BR_MISP_RETIRED.ALL_BRANCHES`, `BR_INST_RETIRED.ALL_BRANCHES`, `LONGEST_LAT_CACHE.MISS`, and `CPU_CLK_UNHALTED.REF_TSC`, plus `msr@tsc@`.
- Risks: expressions assume those base events exist and are named exactly as referenced. Division-based metrics can become undefined or noisy when denominators are zero or heavily multiplexed.
- Study notes: this file is the clearest bridge from raw PMU events to user-facing analysis. It also shows which event names are considered stable enough to be metric building blocks.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/floating-point.json`
- Purpose: focused FP/divider event set for Elkhart Lake.
- Important symbols/configuration: `CYCLES_DIV_BUSY.FPDIV` tracks busy cycles, `MACHINE_CLEARS.FP_ASSIST` tracks microcode assists, and `UOPS_RETIRED.FPDIV` is a PEBS-capable retired FP-divide uop counter.
- Dependencies/integration: shares event-code space with broader machine-clear and uop-retirement events in other files; integrates into performance analysis for FP-heavy workloads or assist-path debugging.
- Risks: `CYCLES_DIV_BUSY.FPDIV` measures unit occupancy, not stall time, so it is easy to overinterpret. `MACHINE_CLEARS.FP_ASSIST` is explicitly not a count of FP operations.
- Study notes: this file is small but semantically important because it distinguishes throughput pressure, retirement count, and assist-path recovery costs.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/frontend.json`
- Purpose: frontend/branch-prediction/cache-fetch event definitions for Elkhart Lake.
- Important symbols/configuration: `BACLEARS.*` subdivides branch predictor corrections by branch type; `DECODE_RESTRICTION.PREDECODE_WRONG` tracks decode throttling from wrong length prediction; `ICACHE.*` covers accesses, hits, and misses.
- Dependencies/integration: complements topdown frontend-bound slots in `pipeline.json` and instruction-fetch memory stall events in `cache.json`.
- Risks: `ICACHE.*` descriptions emphasize cacheline/new-byte-chunk semantics rather than every fetch, so these counters are not raw instruction counts. `BACLEARS` variants are specific predictor-correction signals and should not be conflated with retired mispredicts.
- Study notes: this file captures “why fetch/decode underdelivered” at a lower level than the slot-based topdown events.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/memory.json`
- Purpose: memory-path event catalog for Elkhart Lake, especially offcore-response views of DRAM vs L3-miss behavior plus misalignment and memory-ordering clears.
- Important symbols/configuration: includes `MISALIGN_MEM_REF.*`, `MACHINE_CLEARS.MEMORY_ORDERING`, and many `OCR.*` events parameterized by `MSRIndex`/`MSRValue`. Several names have both `DRAM` and `LOCAL_DRAM`, plus `L3_MISS` and `L3_MISS_LOCAL`.
- Dependencies/integration: depends on the same offcore-response filter schema as `cache.json`; works with cache/offcore families to classify misses beyond the LLC.
- Risks: there is visible aliasing/duplication where `DRAM` and `LOCAL_DRAM` or `L3_MISS` and `L3_MISS_LOCAL` carry identical encodings in this subset; consumers must treat them as semantic aliases, not independent signals. Deprecated `OCR.DEMAND_DATA_RD.*` entries must be mapped carefully.
- Study notes: this file extends the cache story from “LLC hit/miss” to “where the response came from,” but it stays within the expressiveness of offcore MSR filters rather than adding new counter hardware.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/other.json`
- Purpose: miscellaneous Elkhart Lake events that do not fit cleanly into cache/frontend/pipeline buckets, including bus locks, interrupt behavior, and generic offcore request classes.
- Important symbols/configuration: `BUS_LOCK.*`, `HW_INTERRUPTS.*`, and `OCR.*` entries for any-response/outstanding categories such as `OCR.ALL_CODE_RD.ANY_RESPONSE`, `OCR.PREFETCHES.ANY_RESPONSE`, and `OCR.UC_RD.OUTSTANDING`. Several names are explicit deprecations.
- Dependencies/integration: links older names to replacements (`BUS_LOCK.ALL` to `BUS_LOCK.SELF_LOCKS`, `C0_STALLS.*` to `MEM_BOUND_STALLS.*`) and provides broad request classes that complement the more specific cache/memory OCR definitions.
- Risks: deprecated compatibility names increase ambiguity in downstream tooling or documentation. Some events rely on `EdgeDetect` or `CounterMask`, so they are not interchangeable with simple accumulating counters.
- Study notes: this file is effectively a compatibility and catch-all layer; it is valuable for studying naming evolution in the PMU catalog.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/pipeline.json`
- Purpose: execution-pipeline and topdown analysis event catalog for Elkhart Lake, including retired branches, clocks, uops, machine clears, load blocks, and FE/BE/bad-speculation/retiring slot metrics.
- Important symbols/configuration: fixed-counter aliases are explicit (`INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.CORE`, `CPU_CLK_UNHALTED.REF_TSC`), while programmable aliases (`*_P`) are also present. Topdown families are `TOPDOWN_BAD_SPECULATION.*`, `TOPDOWN_BE_BOUND.*`, `TOPDOWN_FE_BOUND.*`, and `TOPDOWN_RETIRING.ALL`.
- Dependencies/integration: this is the backbone for `ehl-metrics.json` because metrics reference `INST_RETIRED.ANY`, branch retired/mispredict events, and clocks. It also complements lower-level frontend/cache files by turning symptoms into slot-accounting views.
- Risks: aliases between fixed and programmable versions must be preserved correctly. Deprecated names such as `TOPDOWN_BAD_SPECULATION.MONUKE` and `TOPDOWN_BE_BOUND.STORE_BUFFER` should not be used for new work. Topdown events count slots, not instructions or cycles directly.
- Study notes: this file is the best place to understand how Elkhart Lake exposes Intel topdown methodology in raw event form. It also shows the architectural distinction between retired-event PEBS sampling and slot-based occupancy counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/virtual-memory.json`
- Purpose: TLB/page-walk/EPT-related event catalog for Elkhart Lake.
- Important symbols/configuration: families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB*`, `EPT.*`, `LD_BLOCKS.DTLB_MISS`, and PEBS-capable `MEM_UOPS_RETIRED.DTLB_MISS*`. Events split completed walks by page size and include `WALK_PENDING` occupancy counters.
- Dependencies/integration: complements frontend/cache/pipeline views by exposing address-translation costs and virtualization-specific EPT activity.
- Risks: pending-walk counters are occupancy-like, while walk-completed counters are event-like; mixing them without normalization can mislead. EPT events are only meaningful in virtualization contexts.
- Study notes: this file is structured symmetrically across load/store/instruction translations, which makes it useful for comparing where translation pressure originates.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/cache.json`
- Purpose: cache/offcore/memory-access PMU catalog for Emerald Rapids, much broader than the Elkhart Lake subset and reflecting server-class topology and remote-cache/remote-socket distinctions.
- Important symbols/configuration: includes snoop response events (`CORE_SNOOP_RESPONSE.*`), L1/L2 request/line events, `LONGEST_LAT_CACHE.*`, retired memory instruction/uop/load-source events, offcore-response families using `EventCode: "0x2A,0x2B"` with `MSRIndex`/`MSRValue`, `OFFCORE_REQUESTS*`, bus-lock-related `SQ_MISC.BUS_LOCK`, and software prefetch counters.
- Dependencies/integration: depends on a richer PMU schema with 8 generic core counters visible in the matching `counter.json`. Offcore events incorporate remote, SNC, and snoop-forward distinctions that imply tighter coupling to server uncore/coherence behavior.
- Risks: there are many aliases (`L2_REQUEST.ALL` vs `L2_RQSTS.REFERENCES`, `L2_REQUEST.MISS` vs `L2_RQSTS.MISS`) and semantic near-duplicates across remote/local/SNC variants. The multi-code offcore format (`0x2A,0x2B`) and large `MSRValue` masks are easy failure points for parsers.
- Study notes: compared with Elkhart Lake, this file shifts from compact client-core accounting to detailed locality and coherence-source attribution. The presence of remote-socket and SNC variants is the main architectural difference visible in the data.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/counter.json`
- Purpose: counter-topology manifest for Emerald Rapids across core and multiple uncore units.
- Important symbols/configuration: `core` exposes `CountersNumFixed: 4` and `CountersNumGeneric: 8`; many uncore units are listed separately, including `PCU`, `IRP`, `M2PCIe`, `IIO`, `iMC`, `M2M`, `M3UPI`, `UPI`, `CHA`, `CXLCM`, `CXLDP`, `MCHBM`, `M2HBM`, `UBOX`, and `MDF`.
- Dependencies/integration: this metadata defines the scheduling envelope for both core PMU JSON files and uncore event sets elsewhere in the architecture tree.
- Risks: mixed-unit inventories mean consumers must bind events to the correct PMU domain; assuming a core-only model would be incorrect for this architecture. Counter counts vary significantly by unit.
- Study notes: the contrast with Elkhart Lake is stark: Emerald Rapids exposes a multi-unit server platform view, not just a single `core` PMU envelope.
