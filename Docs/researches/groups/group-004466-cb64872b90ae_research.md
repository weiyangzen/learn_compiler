## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/memory.json`
- Purpose: Broadwell core-PMU event catalog for memory behavior, TSX/HLE/RTM activity, misalignment, machine clears from memory ordering, sampled load-latency thresholds, and a very large `OFFCORE_RESPONSE.*` matrix.
- Important symbols/configuration: events are expressed as JSON records with `EventName`, `EventCode`, `UMask`, `Counter`, optional `PEBS`, `Data_LA`, `MSRIndex`, `MSRValue`, `Errata`, and `SampleAfterValue`. Notable families are `HLE_RETIRED.*`, `RTM_RETIRED.*`, `TX_EXEC.*`, `TX_MEM.*`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `MISALIGN_MEM_REF.*`, `MACHINE_CLEARS.MEMORY_ORDERING`, and many `OFFCORE_RESPONSE.*`.
- Dependencies: tightly bound to Broadwell PMU semantics, especially PEBS support, counter constraints, and model-specific MSRs. `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` depends on `MSRIndex 0x3F6` and uses counter `3` plus `Data_LA=1`; `OFFCORE_RESPONSE.*` depends on `MSRIndex 0x1a6,0x1a7` and encoded `MSRValue` filters.
- Integration role: this is data that `perf` can ingest to expose stable symbolic event names instead of raw event encodings; the `OFFCORE_RESPONSE` block gives precomposed request/supplier/snoop combinations that higher-level tools can select directly.
- Risks: the file is highly repetitive and string-encoded, so transcription errors in `MSRValue`, `UMask`, or counter restrictions are hard to detect mechanically. Errata-tagged latency events (`BDM100`, `BDM35`) and transaction/page-precise events require caution when interpreting results.
- Study notes: the `OFFCORE_RESPONSE` naming scheme is the main structure to learn: request class (`DEMAND_DATA_RD`, `PF_L2_DATA_RD`, `ALL_RFO`, etc.) + cache outcome (`L3_HIT`, `L3_MISS_LOCAL_DRAM`, `SUPPLIER_NONE`) + snoop result. TSX-related families split cleanly into retired outcomes (`HLE_RETIRED.*`, `RTM_RETIRED.*`) versus causal categories (`TX_EXEC.*`, `TX_MEM.*`).

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/metricgroups.json`
- Purpose: label-to-description map for metric groups used by Broadwell top-down and derived metric presentation.
- Important symbols/configuration: keys are group names only; values are short descriptions. There are broad functional groups (`Backend`, `Frontend`, `MemoryBound`, `Branches`), top-down level groups (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), and many issue/category groups such as `tma_memory_bound_group` or `tma_issueTLB`.
- Dependencies: this file depends on metric definitions elsewhere; it does not define formulas or membership. It is purely metadata for names already known to `perf`’s metric machinery.
- Integration role: provides user-facing grouping text so metrics can be organized in `perf` output and browsed by category instead of only as a flat list.
- Risks: there are multiple aliases for near-identical concepts (`MachineClears` and `Machine_Clears`, `MemoryBW` and `Memory_BW`, `TopdownL*` and `tma_L*_group`), so downstream consumers must treat names consistently. Provenance strings indicate spreadsheet import rather than hand-curated semantics.
- Study notes: this file is useful for taxonomy, not behavior. When reading Broadwell metrics, use it to understand intended grouping boundaries, but look elsewhere for actual metric formulas.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/other.json`
- Purpose: small supplemental event set for privilege-level cycles and lock-duration behavior that does not fit the bigger category files.
- Important symbols/configuration: `CPL_CYCLES.RING0`, `CPL_CYCLES.RING0_TRANS`, `CPL_CYCLES.RING123`, and `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION`. `RING0_TRANS` adds `CounterMask=1` and `EdgeDetect=1`, so it counts transitions rather than residency.
- Dependencies: Broadwell core PMU event encodings; no extra MSR programming is visible here.
- Integration role: fills gaps for OS/kernel versus user-mode time attribution and for diagnosing split-lock or uncacheable-lock penalties.
- Risks: `CPL_CYCLES` events can be misread as elapsed time rather than unhalted-cycle residency, and transition-count semantics differ from duration-count semantics. Split-lock counts describe pathological lock behavior but do not localize the offending instruction on their own.
- Study notes: this file is a good reminder that some perf events are mode/accounting aids, not microarchitectural bottleneck counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/pipeline.json`
- Purpose: main Broadwell core execution/pipeline event catalog covering branch execution/retirement/misprediction, cycle activity, instruction/uop flow, resource stalls, recovery, port usage, machine clears, LSD usage, and related backend/front-end indicators.
- Important symbols/configuration: major families include `BR_INST_EXEC.*`, `BR_INST_RETIRED.*`, `BR_MISP_EXEC.*`, `BR_MISP_RETIRED.*`, `CPU_CLK_*`, `CYCLE_ACTIVITY.*`, `INST_RETIRED.*`, `INT_MISC.*`, `LD_BLOCKS*`, `LSD.*`, `MACHINE_CLEARS.*`, `RESOURCE_STALLS.*`, `RS_EVENTS.*`, `UOPS_DISPATCHED_PORT.*`, `UOPS_EXECUTED.*`, `UOPS_EXECUTED_PORT.*`, `UOPS_ISSUED.*`, and `UOPS_RETIRED.*`. Fixed counters are used for architectural anchors like `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, and `CPU_CLK_UNHALTED.REF_TSC`.
- Dependencies: relies on Broadwell PMU support for PEBS, fixed counters, `AnyThread`, `EdgeDetect`, `Invert`, and `CounterMask`. Several events carry errata markers such as `BDW98`, `BDM61`, `BDM11`, and `BDM55`.
- Integration role: this is the core data source for perf analyses of control flow, throughput, stalls, and top-down style reasoning. Many higher-level metrics likely build from these architectural and microarchitectural primitives.
- Risks: several names are near-synonyms or aliases with slightly different scope, for example `CPU_CLK_THREAD_UNHALTED.*` versus `CPU_CLK_UNHALTED.*`, and `CYCLE_ACTIVITY.*_MISS` versus `*_PENDING`. Counter-mask and invert semantics are essential; misreading them changes an event from “count uops” to “count cycles satisfying a threshold.”
- Study notes: read this file by family, not linearly. The most reusable anchors are fixed-cycle/instruction events, branch retire/mispredict events, `RESOURCE_STALLS.*`, `CYCLE_ACTIVITY.*`, and the uop-dispatch/execute/retire families for locating whether pressure is at allocation, execution ports, or retirement.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/uncore-cache.json`
- Purpose: Broadwell uncore cache/CBox event catalog for LLC lookup states, snoop responses, and package-level uncore clocking.
- Important symbols/configuration: `UNC_CBO_CACHE_LOOKUP.*` distinguishes request type (`ANY`, `READ`, `WRITE`) and MESI result (`M`, `ES`, `I`, `MESI`); `UNC_CBO_XSNP_RESPONSE.*` covers cross-core snoop outcomes; `UNC_CLOCK.SOCKET` is a fixed uncore clock counter. Records add `Unit` and `PerPkg=1`, with counters limited to `0,1` or `FIXED`.
- Dependencies: uncore PMU units must exist and be addressed by unit name, mainly `CBOX` and `cbox_0`. These are package-scoped rather than per-core events.
- Integration role: supports LLC and snoop/coherency analysis that core PMU events cannot express directly, especially package-level cache hit-state and snoop-response measurements.
- Risks: uncore events are not interchangeable with core events; users must select the right PMU unit and aggregation scope. MESI-state distinctions are precise but easy to misuse if the consumer assumes all LLC hits are equivalent.
- Study notes: this file is compact and structured. The main pattern is “lookup type + coherence state,” which makes it easier to map to cache-coherency questions than the much denser core offcore-response table.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/uncore-interconnect.json`
- Purpose: uncore arbitration/interconnect tracking events for request allocation and occupancy in the ARB unit.
- Important symbols/configuration: families are `UNC_ARB_COH_TRK_REQUESTS.ALL`, `UNC_ARB_TRK_OCCUPANCY.*`, and `UNC_ARB_TRK_REQUESTS.*`. Occupancy events count per-cycle outstanding entries; request events count allocations. `DRD_DIRECT` isolates coherent data-read direct-data mode.
- Dependencies: uses uncore `ARB` PMU unit with `PerPkg=1`, limited counters (`0` or `0,1`), and sometimes `CounterMask=1` to turn occupancy into “cycles with at least one request.”
- Integration role: gives package-level visibility into interconnect/request-tracker pressure, complementing cache and core-memory events.
- Risks: occupancy counters and request-allocation counters measure different dimensions and should not be compared directly without normalization. The descriptions mix coherent and non-coherent traffic, so interpretation depends on which specific event is chosen.
- Study notes: this file is small but conceptually important because it exposes queueing/traffic pressure between cores and memory/uncore rather than local execution effects.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/virtual-memory.json`
- Purpose: Broadwell TLB/page-walk/EPT event catalog for load/store/code translation misses, walk completion and duration, walker cache locality, and TLB flushes.
- Important symbols/configuration: primary families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `EPT.WALK_CYCLES`, `ITLB.ITLB_FLUSH`, `PAGE_WALKER_LOADS.*`, and `TLB_FLUSH.*`. Page-size splits are explicit through `*_4K`, `*_2M_4M`, and `*_1G`; walk-duration events use `UMask 0x10`.
- Dependencies: all three miss families are marked repeatedly with erratum `BDM69`; walker-load events also carry `BDM98`. These are core PMU events with ordinary counters, no extra MSR programming shown.
- Integration role: provides the raw counters needed to separate TLB miss rate, page-walk latency, page size effects, walker-cache locality, and virtualization-related translation overhead.
- Risks: several public descriptions appear copy-adapted and imperfect, so the event names and masks are more trustworthy than prose alone. Because many events are errata-tagged, precise quantitative use should be checked against Broadwell errata guidance.
- Study notes: the file is organized around a consistent ladder: “miss causes walk,” “STLB hit,” “walk completed by page size,” and “walk duration.” `PAGE_WALKER_LOADS.*` then explains where the walker sourced its data, which is the natural next step after observing high walk counts or duration.
