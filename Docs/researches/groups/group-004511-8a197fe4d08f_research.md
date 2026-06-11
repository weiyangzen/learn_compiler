## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/pipeline.json`
Purpose: large Meteor Lake core PMU event catalog for pipeline, branch, clocks, stalls, topdown, uops, vector, and assist metrics. It mixes `cpu_core` and `cpu_atom` entries in one table, so the same `EventName` often exists twice with different encodings and semantics.

Important symbols/configuration: common schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and `Unit`; some entries add `CounterMask`, `EdgeDetect`, `Invert`, `Errata`, `Deprecated`, or `MSRIndex`/`MSRValue`. Notable groups are retired/mispredicted branches (`BR_*`), clocks (`CPU_CLK_UNHALTED.*`), topdown slots (`TOPDOWN.*`, `TOPDOWN_*`), memory/load-stall proxies (`CYCLE_ACTIVITY.*`, `EXE_ACTIVITY.*`), LSD/RS/resource stalls, vector retire events, and uop issue/execute/retire events. Fixed counters are explicitly modeled for `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.*`, and `TOPDOWN.SLOTS`.

Dependencies/integration role: these entries depend on PMU unit selection via `Unit` and on hardware support for fixed counters, PEBS/retire-latency style precise events, and sometimes extra MSR programming. The file acts as the per-model vocabulary for perf-style event lookup and aliasing.

Risks: same event names span `cpu_core` and `cpu_atom` with different `EventCode`/`UMask`; consumers must disambiguate by `Unit`. Deprecated aliases (`BR_INST_RETIRED.IND_CALL`, `MACHINE_CLEARS.SLOW`) and errata-tagged events need filtering. Some descriptions mention PDIST, PEBS cost sampling, or sticky overflow behavior, so naive metric equivalence across units is unsafe.

Study notes: read this as a taxonomy rather than a flat list. First separate `cpu_core` from `cpu_atom`, then group by branches, clocks, topdown, memory stalls, and uops; the repeated naming patterns make the model much easier to navigate.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/uncore-cache.json`
Purpose: tiny Meteor Lake uncore cache-box event table for `HAC_CBO` allocation tracking.

Important symbols/configuration: two events are exposed, `UNC_HAC_CBO_TOR_ALLOCATION.ALL` and `.DRD`, both with `PerPkg: "1"`, `Counter: "0,1"`, and `Unit: "HAC_CBO"`. `EventCode` is shared (`0x35`) and differentiated by `UMask`.

Dependencies/integration role: package-scoped uncore PMU events, not per-core events. They fit into cache/home-agent monitoring around TOR allocation pressure and read allocation traffic.

Risks: extremely narrow coverage; consumers may overgeneralize these as “cache activity” when they only describe TOR allocations. `PerPkg` means aggregation semantics differ from core PMUs.

Study notes: treat this as a specialized adjunct to the broader uncore interconnect/memory tables, not a general cache hierarchy description.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/uncore-interconnect.json`
Purpose: Meteor Lake uncore interconnect and arbitration event catalog for `ARB` and `HAC_ARB`.

Important symbols/configuration: events track data occupancy (`UNC_ARB_DAT_OCCUPANCY.RD`), coherent request tracker allocation, request classes (`...REQ_TRK_REQUEST.DRD`), and transaction totals/reads/writes (`UNC_HAC_ARB_TRANSACTIONS.*`). All entries are `PerPkg: "1"`; one event is flagged `Experimental: "1"`.

Dependencies/integration role: these counters model interconnect request flow and coherent traffic outside the core PMU. `Unit` distinguishes arbitration block instances (`ARB` vs `HAC_ARB`).

Risks: naming is close but not identical across request trackers, coherent trackers, and transactions, so misreading request allocation as completed traffic is easy. The experimental flag suggests unstable semantics or incomplete validation.

Study notes: separate occupancy, request allocation, and transaction completion mentally; they measure different pipeline stages of interconnect activity.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/uncore-memory.json`
Purpose: Meteor Lake memory-controller and IMC bandwidth/command event definitions, combining free-running counters and standard iMC programmable events.

Important symbols/configuration: free-running units `imc_free_running_0` and `_1` expose `UNC_MC{0,1}_{RDCAS,WRCAS,TOTAL_REQCOUNT}_FREERUN` with fixed `EventCode: 0xff` and slot-specific `Counter` indices. Standard `iMC` events include ACT/CAS/PRE command counts, read/write/total data transfer counts, and thermal state indicators, all `PerPkg: "1"`.

Dependencies/integration role: these entries cover DRAM command traffic and transferred data at the memory-controller layer, complementing core-side miss metrics and uncore interconnect request metrics.

Risks: free-running counters and regular `iMC` events use different units and likely different programming/collection behavior. Data counters increment in 32B chunks, not bytes directly; request totals can exceed realized DRAM bandwidth due to merging, which the descriptions explicitly warn about. Thermal events are marked experimental.

Study notes: distinguish command counts (`ACT`, `CAS`, `PRE`) from transfer volume (`*_DATA`) and from ingress request counts (`TOTAL_REQCOUNT_FREERUN`); they answer different performance questions.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/uncore-other.json`
Purpose: single fixed uncore socket clock definition.

Important symbols/configuration: `UNC_CLOCK.SOCKET` uses `Counter: "FIXED"`, `EventCode: "0xff"`, `PerPkg: "1"`, and `Unit: "CNCU"`. Description says it is a 48-bit fixed UCLK cycle counter.

Dependencies/integration role: likely denominator/reference timing source for package-level uncore measurements.

Risks: only one event exists, so consumers must not assume a fuller `CNCU` event set from this file. Fixed-counter semantics differ from programmable PMUs.

Study notes: this is a reference counter, not a workload classifier; pair it with other uncore events for rates.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/virtual-memory.json`
Purpose: Meteor Lake TLB and page-walk event catalog across load, store, and instruction-side translation activity, again split between `cpu_atom` and `cpu_core`.

Important symbols/configuration: principal families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, plus `LD_HEAD.DTLB_MISS_AT_RET`. Important dimensions are STLB hit vs walk, active vs pending vs completed walks, and page-size specialization (`_4K`, `_2M_4M`, `_1G`). `cpu_core` entries use event codes `0x11`/`0x12`/`0x13`; many `cpu_atom` counterparts use `0x08`, `0x49`, or `0x85`.

Dependencies/integration role: translation-side PMU data for diagnosing TLB locality, walk pressure, and retirement blockage. The file complements cache/memory events by exposing address-translation overhead.

Risks: same event family names map to different encodings between core and atom units. “Pending” events are cycle-accumulating occupancy measures, not walk counts; “active” uses `CounterMask` thresholds on some core events. Page-size-specific subevents are partial views of the aggregate walk metrics.

Study notes: first classify each event by access type (load/store/ifetch), then by outcome (STLB hit, walk completed, walk pending/active). That yields a clean mental model of translation behavior.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/cache.json`
Purpose: large Nehalem-EP cache/memory hierarchy PMU table covering L1/L2 activity, longest-latency cache, retired memory ops, and an extensive `OFFCORE_RESPONSE.*` matrix.

Important symbols/configuration: local cache events use traditional `EventCode`/`UMask` pairs for L1D, L1I, L2 requests/transactions, writebacks, locks, and prefetches. Precise memory events use `PEBS`, sometimes `MSRIndex`/`MSRValue` threshold programming (`MEM_INST_RETIRED.LATENCY_ABOVE_THRESHOLD_*`). `OFFCORE_RESPONSE.*` entries all share `EventCode: 0xB7`, fixed `Counter: "2"`, and are differentiated by `MSRValue` bitmasks selecting request and response filters.

Dependencies/integration role: this is both a cache hierarchy event list and the main binary-tooling specification for offcore response filter programming on Nehalem-EP. It is central to memory-source attribution.

Risks: the offcore matrix is easy to misuse because semantics live mostly in `MSRValue`, not just in the event name. Counter availability is constrained: many offcore events are counter-2-only, and latency-threshold PEBS events are counter-3-only. Similar names differ only by request class (`ANY_DATA`, `ANY_IFETCH`, `DATA_IN`, `PF_DATA_RD`, etc.), so filter mistakes can silently distort analyses.

Study notes: split this file into three conceptual blocks: on-core cache events, PEBS retired-memory events, and `OFFCORE_RESPONSE` filters. The offcore block is best studied as request-selector bits crossed with response-location bits.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/counter.json`
Purpose: compact Nehalem-EP PMU capability declaration.

Important symbols/configuration: `Unit: "core"`, `CountersNumFixed: "4"`, `CountersNumGeneric: "4"`.

Dependencies/integration role: this metadata constrains scheduling of the Nehalem-EP events defined in sibling JSON files, especially fixed-counter aliases and limited-counter offcore/PEBS events.

Risks: tools must reconcile this generic/fixed count with per-event counter restrictions elsewhere; availability is not uniform just because four generic counters exist.

Study notes: use this file as a hardware-capacity baseline before interpreting event tables.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/floating-point.json`
Purpose: Nehalem-EP floating-point and SIMD execution event catalog.

Important symbols/configuration: includes precise FP assist events (`FP_ASSIST.*` with `PEBS: "1"`), FP/MMX transition events (`FP_MMX_TRANS.*`), scalar/vector floating-point execution classes (`FP_COMP_OPS_EXE.*`), and SIMD integer operation families for 64-bit and 128-bit forms (`SIMD_INT_64.*`, `SIMD_INT_128.*`). Most entries are standard counter events on `0,1,2,3`.

Dependencies/integration role: provides the FP/SIMD execution lens missing from the cache/front-end files, useful for workload classification and assist diagnosis.

Risks: naming mixes datatype width, instruction family, and operation class; `SSE_FP`, `SSE_SINGLE_PRECISION`, and `SSE_DOUBLE_PRECISION` are related but not interchangeable. Assist events are precise while most execution counters are not, so sampling expectations differ.

Study notes: read by three layers: assists, domain transitions, and execution mix. The packed/scalar and width splits are the key organizing dimensions.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/frontend.json`
Purpose: minimal Nehalem-EP front-end/decode event set.

Important symbols/configuration: `MACRO_INSTS.DECODED`, `MACRO_INSTS.FUSIONS_DECODED`, and `TWO_UOP_INSTS_DECODED` expose decoded macro-instruction and fusion characteristics.

Dependencies/integration role: complements broader execution/cache tables with a small decode-side view. All events are regular core counters.

Risks: coverage is sparse; this is not a full front-end stall model. The two macro-instruction events are related but measure different phenomena: total decode volume vs fusion opportunities realized.

Study notes: useful mainly as a decode mix sanity check, not as a complete front-end bottleneck toolkit.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/memory.json`
Purpose: Nehalem-EP memory-focused subset of the `OFFCORE_RESPONSE.*` space, specifically DRAM and LLC-miss derived aliases.

Important symbols/configuration: every entry is `EventCode: 0xB7`, `Counter: "2"`, `UMask: "0x1"`, with `MSRIndex: "0x1A6"` and an `MSRValue` choosing DRAM-only or any-LLC-miss response filters. Families mirror the broader request taxonomy: `ANY_DATA`, `ANY_IFETCH`, `ANY_REQUEST`, `ANY_RFO`, `COREWB`, `DATA_IFETCH`, `DATA_IN`, `DEMAND_*`, `PF_*`, `PREFETCH`, `OTHER`.

Dependencies/integration role: this file is a curated memory-attribution layer over the larger offcore-response machinery. It narrows analysis to DRAM residency and LLC misses.

Risks: these are aliases over programmable MSR filter values, so correctness depends on the consumer honoring `MSRIndex`/`MSRValue`. Because all events share counter 2, multiplexing pressure is inherent. “ANY_DRAM” and “ANY_LLC_MISS” are not equivalent: the former is response-location filtered, the latter includes all miss destinations.

Study notes: best understood as a reduced view of the offcore matrix optimized for memory hierarchy questions rather than cache-hit taxonomy.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/other.json`
Purpose: miscellaneous Nehalem-EP events that do not fit cleanly into cache, memory, FP, or front-end buckets.

Important symbols/configuration: includes segment rename and rename stalls (`ES_REG_RENAMES`, `SEG_RENAME_STALLS`), I/O transactions, load dispatch source classification (`LOAD_DISPATCH.*`), aliasing (`PARTIAL_ADDRESS_ALIAS`), store-buffer drain, snoop response type (`SNOOP_RESPONSE.*`), and super-queue fullness.

Dependencies/integration role: fills out microarchitectural blind spots around renaming, load/store machinery, coherence responses, and queue pressure.

Risks: several names are terse and pipeline-internal (`RS_DELAYED`, `SQ_FULL_STALL_CYCLES`), so interpretation depends heavily on their brief descriptions. `LOAD_DISPATCH.*` subevents partition dispatch paths and should not be casually summed without understanding overlap semantics from the masks.

Study notes: this file is best used for targeted diagnosis after a higher-level symptom is already known from cache/front-end/memory counters.
