## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/uncore-cache.json`
- Purpose: Grand Ridge uncore cache/CHA event catalog for `perf`, covering `CHACMS` and `CHA` units with clock, distress/throttle, LLC lookup, victimization, request, queue, TOR insert, and TOR occupancy metrics.
- Important symbols/config: `EventName` is the exported perf alias; `Unit` distinguishes `CHACMS` vs `CHA`; `EventCode`+`UMask` encode the PMU selector; `Counter` constrains usable counters; `PerPkg: "1"` marks package-scoped events. Several lookup/TOR events use large composite `UMask` values and repeated “LOCAL/HIT/MISS” families.
- Dependencies/integration: Depends on perf’s JSON PMU parser understanding extra fields like `PortMask`, `Experimental`, and `PublicDescription`. Integrates as the Grand Ridge uncore cache taxonomy that users select by symbolic event name.
- Risks/study notes: This file is dense and filter-heavy. Some descriptions explicitly warn that the CHA LLC lookup equation is non-standard and requires specific state/filter bits or the event counts nothing. There is heavy near-duplication between `TOR_INSERTS` and `TOR_OCCUPANCY`, so review should verify name/code/mask symmetry and watch for copy/paste drift in long opcode matrices.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/uncore-interconnect.json`
- Purpose: Defines Grand Ridge interconnect-side uncore events for `B2CMI`, `IRP`, and `UBOX`, focusing on mesh-to-memory traffic, tracker/prefetch CAM state, snoop responses, IRP queueing, and UBOX message receive.
- Important symbols/config: `UNC_B2CMI_IMC_READS.*` and `UNC_B2CMI_IMC_WRITES.*` expose memory-side request classes; `UNC_I_*` covers IRP clocking, FAF occupancy, misc timeout/lost-forward signals, and snoop response buckets; `UNC_U_EVENT_MSG.MSI_RCVD` is limited to `Counter: "0,1"` on `UBOX`.
- Dependencies/integration: Consumed alongside other Grand Ridge uncore JSONs, with unit names mapping to different PMU devices. Counter limits and per-unit event families are critical for perf event scheduling.
- Risks/study notes: Coverage is narrower than the cache file and some events are marked `Experimental`. A few descriptions are terse or channel-specific (`CH0` only), so users need to confirm whether missing channels are intentionally unsupported or just absent from this subset.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/uncore-io.json`
- Purpose: Grand Ridge integrated I/O (`IIO`) PMU table for PCIe/completion-buffer activity, CPU-to-device and device-to-CPU data/transaction flows, IOMMU behavior, request target classification, and page-walk tracker occupancy.
- Important symbols/config: `PortMask` splits events by `PART0`..`PART7` and `ALL_PARTS`; `FCMask` appears on many IIO events and likely participates in request-class filtering; some occupancy/data events only allow `Counter: "0,1"` or `Counter: "2,3"`, which matters for multiplexing.
- Dependencies/integration: Depends on perf supporting IIO-specific selector fields such as `PortMask` and `FCMask`. Integrates as the PCIe/IOMMU observability layer complementary to cache and memory-controller files.
- Risks/study notes: This file is especially copy/paste-prone because many events differ only by part bit. Some `BriefDescription` values are just `"-"`, so the event name and masks carry most of the semantics. Counter-subset restrictions are easy to miss and can cause scheduling conflicts or confusing “cannot be scheduled” behavior.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/uncore-memory.json`
- Purpose: Grand Ridge integrated memory controller (`IMC`) event definitions for DRAM activates/precharges/CAS, queue inserts/occupancy, throttling, power-down, MR4 refresh/temperature behavior, and subchannel/pseudochannel activity.
- Important symbols/config: `Unit: "IMC"` throughout; many events are split by `SCH0/SCH1`, `PCH0/PCH1`, rank, or DIMM slot. `UNC_M_CAS_COUNT_*`, `UNC_M_RPQ_*`, and `UNC_M_WPQ_*` are the main bandwidth/queue families; `UNC_M_CLOCKTICKS` and `UNC_M_HCLOCKTICKS` provide timing baselines.
- Dependencies/integration: Works with perf’s uncore-memory PMU support and the broader Grand Ridge PMU catalog. The file encodes the controller topology directly in names rather than in external schema.
- Risks/study notes: Many events are labeled `Experimental`; several descriptions are vague or placeholder-like, especially thermal/throttle entries. Because topology is embedded in names and masks, validation should focus on whether subchannel/pseudochannel masks are internally consistent and whether sampling users understand these are per-package IMC views, not per-core metrics.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/uncore-power.json`
- Purpose: Minimal Grand Ridge power-control PMU table, currently exposing only `UNC_P_CLOCKTICKS` for the `PCU`.
- Important symbols/config: `Unit: "PCU"`, `EventCode: "0x01"`, `PerPkg: "1"`, counters `0..3`. `PublicDescription` clarifies this is a fixed-rate 1 GHz wall-time-style clock source.
- Dependencies/integration: Serves as the PCU entry in the same perf uncore event hierarchy as the larger cache/IIO/IMC tables.
- Risks/study notes: The file is tiny, so completeness is the main open question. The clocktick event is useful as a denominator/reference but offers no direct power-state breakdown by itself.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/virtual-memory.json`
- Purpose: Core PMU events for Grand Ridge virtual-memory and TLB behavior: DTLB load/store misses, ITLB misses, walk completion/pending state, STLB hits, and a load-head stall signal tied to DTLB miss retirement blocking.
- Important symbols/config: Uses only core-level fields (`Counter`, `EventCode`, `UMask`, `SampleAfterValue`) with no `Unit`, unlike uncore files. Families are highly regular: `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, plus `LD_HEAD.DTLB_MISS_AT_RET`.
- Dependencies/integration: Feeds perf’s architectural/core PMU event list rather than named uncore devices. The provided `SampleAfterValue` hints these events are intended for sampling as well as counting.
- Risks/study notes: The descriptions distinguish “walk completed” from “walk pending” carefully; users can misuse these if they interpret occupancy-like pending counts as event counts. There is also minor inconsistency in `SampleAfterValue` magnitudes across similar events, worth checking if sample defaults are curated or accidental.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/cache.json`
- Purpose: Granite Rapids core cache/memory hierarchy event catalog covering L1/L2/L3 behavior, memory-load/store retirement sources, offcore request/latency tracking, software prefetches, and many OCR/offcore-response filters including CXL and SNC distinctions.
- Important symbols/config: Mixes simple architectural encodings (`EventCode`+`UMask`) with offcore-response programming via paired `EventCode: "0x2A,0x2B"` plus `MSRIndex`/`MSRValue`. `Data_LA` appears on latency-attribution retirement events. Several event pairs are explicit aliases (`L2_REQUEST.*` vs `L2_RQSTS.*`).
- Dependencies/integration: Depends on perf supporting offcore response MSR programming and data-source/latency-capable PEBS-style metadata fields. Integrates as a high-level user-facing performance vocabulary for Granite Rapids core cache and memory analysis.
- Risks/study notes: This is the most semantically dense file in the set. Alias pairs must stay synchronized. OCR events are easy to misprogram if the JSON-to-MSR translation changes. The file also mixes raw counting, occupancy-style counts, and retired-source attribution, so consumers must not compare them as if they were the same measurement class.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/counter.json`
- Purpose: Granite Rapids PMU inventory file describing generic/fixed counter counts per PMU unit.
- Important symbols/config: Each object maps `Unit` to `CountersNumFixed` and `CountersNumGeneric`. Core declares `4` fixed and `8` generic counters; most uncore units expose `4` generic; `UBOX` exposes `2`; `CXLCM` exposes `8`.
- Dependencies/integration: This file is the structural companion to the event JSONs; schedulers and tooling can use it to determine whether an event set is placeable on a PMU.
- Risks/study notes: Numeric values are inconsistently encoded as strings and bare numbers, which is a schema-hygiene risk if consumers are strict about types. It also lists units not present in the provided Granite Rapids event files (`CXLCM`, `CXLDP`, `B2HOT`, `B2UPI`, `B2CXL`, `MDF`), so this subset is incomplete by design.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/floating-point.json`
- Purpose: Granite Rapids floating-point/core arithmetic PMU catalog covering divider utilization, assists, dispatch-port pressure, retired FP arithmetic instruction classes, and half-precision extensions.
- Important symbols/config: Major families are `ARITH.FPDIV_ACTIVE`, `ASSISTS.*`, `FP_ARITH_DISPATCHED.*`, `FP_ARITH_INST_RETIRED.*`, and `FP_ARITH_INST_RETIRED2.*`. Width/precision breakdown is encoded directly in event names and `UMask`. Several events are documented aliases (`PORT_0`=`V0`, etc.).
- Dependencies/integration: Consumed as core PMU events; no uncore unit field is used. Public descriptions emphasize MXCSR `DAZ`/`FTZ` requirements for many retired-arithmetic counters, which is an important runtime precondition rather than just documentation.
- Risks/study notes: Like the cache file, this mixes aliasing with a large family matrix, so consistency checks matter. The arithmetic-retired events count operations differently by vector width and sometimes double-count fused or dot-product-style instructions, so study should treat them as workload-model counters, not simple instruction counts.
