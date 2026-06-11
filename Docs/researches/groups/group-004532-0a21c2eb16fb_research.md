## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/tgl-metrics.json`

- Purpose: Tiger Lake metric catalog for `perf`, mixing simple power/SMI/TSX ratios with a very large Topdown Microarchitecture Analysis (TMA) tree and “info” helper metrics.
- Important schema fields: `MetricName`, `MetricExpr`, `MetricGroup`, `BriefDescription`, optional `PublicDescription`, `MetricThreshold`, `ScaleUnit`, `MetricConstraint`, `DefaultMetricgroupName`, and `MetricgroupNoGroup`. The file is expression-driven rather than raw event-driven.
- Important symbols/configuration:
  - Power/package residency metrics use `cstate_*`, `msr@tsc@`, `power@energy-pkg@`, and `CORE_POWER.*`.
  - TMA L1/L2/L3/... hierarchy is encoded by names like `tma_backend_bound`, `tma_memory_bound`, `tma_l1_bound`, `tma_ports_utilized_*`, plus grouping tags such as `TopdownL1`, `tma_L4_group`, `tma_issueBW`.
  - Guarded expressions use `if ... else`, `has_event(...)`, `max`, and `min`; some metrics explicitly tolerate multiplexing or optional events.
  - `MetricConstraint: "NO_GROUP_EVENTS"` marks formulas likely needing isolated scheduling because they combine many counters.
- Dependencies visible here:
  - Cross-references raw core events (`BR_*`, `IDQ.*`, `MEM_*`, `OFFCORE_*`, `EXE_ACTIVITY.*`, `MSR` aliases).
  - Cross-file dependencies include Tiger Lake uncore events such as `UNC_ARB_TRK_REQUESTS.ALL`, `UNC_ARB_COH_TRK_REQUESTS.ALL`, `UNC_CLOCK.SOCKET`, and VM/TLB events such as `DTLB_*` and `ITLB_*`.
- Integration role: this is the semantic layer that turns PMU event JSON catalogs into user-facing derived metrics, thresholds, and perf report groupings.
- Risks:
  - Heavy formula chaining means one bad base event definition or unsupported PMU event can invalidate many downstream metrics.
  - Some expressions divide by counters with no explicit zero guard; correctness depends on perf’s expression semantics and event availability.
  - Thresholds are heuristic, not architectural truth; they encode tuning guidance and may be noisy under multiplexing or SMT.
  - Several metrics depend on uncore/package counters while many others are per-thread or per-core, so scope mismatches matter.
- Study notes:
  - Read it as a DAG: `tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, and `tma_retiring` are foundational.
  - “info” metrics are not just summaries; many are support nodes reused inside higher-level bottleneck formulas.
  - The file shows how perf’s metric DSL models architectural concepts without embedding code.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/uncore-interconnect.json`

- Purpose: raw Tiger Lake uncore ARB/interconnect event definitions used to observe request allocation and occupancy around coherent traffic and memory-controller-facing arbitration.
- Important schema fields: `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, plus `Experimental` and `Deprecated`.
- Important symbols/configuration:
  - Unit is consistently `ARB`; counters are mostly `0` or `0,1`.
  - Occupancy events use `EventCode 0x80/0x85`; request-count events use `0x81/0x84`.
  - Aliases are explicit: `UNC_ARB_REQ_TRK_*` and `UNC_ARB_TRK_*` pairs expose the same underlying signal under different names.
  - `PerPkg: "1"` marks package-scoped counting, which matches later use by system/SoC metrics.
- Dependencies/integration:
  - These raw events feed higher-level Tiger Lake metrics such as DRAM bandwidth, outstanding read latency, and synchronization heuristics in `tgl-metrics.json`.
  - The event names appear directly inside metric expressions, so naming stability is ABI-relevant for perf metric lookup.
- Risks:
  - Deprecated entries remain present; tools must prefer the replacement names to avoid stale aliases.
  - `Experimental: "1"` flags weaker stability expectations.
  - Occupancy vs request-count semantics are easy to confuse; they are not interchangeable in derived latency/bandwidth formulas.
- Study notes:
  - `*_REQUESTS.*` are allocation counts; `*_OCCUPANCY.*` are per-cycle occupancy accumulators.
  - The file is small but central because Tiger Lake system-memory metrics reuse these names directly.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/uncore-memory.json`

- Purpose: Tiger Lake integrated memory-controller free-running counters for DRAM read, write, and total request traffic.
- Important symbols/configuration:
  - Two units are modeled: `imc_free_running_0` and `imc_free_running_1`, each with `TOTAL_REQCOUNT`, `RDCAS_COUNT`, and `WRCAS_COUNT`.
  - All events use `EventCode: 0xff`; differentiation is via `UMask` and `Unit`.
  - `PerPkg: "1"` indicates package-level scope.
  - Descriptions explicitly define the counting granularity as 64-byte DRAM transfers/requests.
- Dependencies/integration:
  - These are raw bandwidth sources for package/system memory analysis; they complement the ARB request/occupancy signals in `uncore-interconnect.json`.
  - Their unit naming suggests perf must bind to specific IMC free-running PMUs rather than core PMUs.
- Risks:
  - `TOTAL_REQCOUNT` counts entering requests, while write combining means it is not identical to final DRAM write-transfer count.
  - Dual-unit layout implies consumers must aggregate both controllers for package totals.
  - Free-running counters may behave differently from programmable generic PMU events, so tooling must know the PMU type.
- Study notes:
  - `RDCAS` and `WRCAS` are direct traffic-volume primitives; the descriptions are precise enough to avoid guessing about read/write semantics.
  - The uniform `0xff` encoding is a hint that PMU unit identity matters as much as the event code.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/uncore-other.json`

- Purpose: defines the Tiger Lake package clock source used by uncore/system metrics.
- Important symbols/configuration:
  - Single event: `UNC_CLOCK.SOCKET`.
  - `Counter: "FIXED"` and `Unit: "CLOCK"` distinguish it from programmable ARB/IMC counters.
  - `PerPkg: "1"` makes it a package-scope timebase.
- Dependencies/integration:
  - `tgl-metrics.json` uses `UNC_CLOCK.SOCKET` as `tma_info_system_socket_clks`, and `UNCORE_FREQ` divides it by dies and time.
- Risks:
  - Because it is a fixed counter, collection assumptions differ from generic event programming.
  - Mixing this package clock with per-thread/per-core numerators can produce misleading ratios if scope is ignored.
- Study notes:
  - This file is tiny but functionally important: many derived SoC metrics need a stable uncore clock denominator.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/virtual-memory.json`

- Purpose: Tiger Lake virtual-memory/TLB event catalog for demand-load, demand-store, and instruction-fetch translation misses, page walks, and TLB flushes.
- Important symbols/configuration:
  - Families: `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, and `TLB_FLUSH.*`.
  - Page-size breakdown is explicit via `*_WALK_COMPLETED_4K`, `*_2M_4M`, and for load/store also `*_1G`.
  - `CounterMask: "1"` on `*_WALK_ACTIVE` turns occupancy into “cycles with at least one walk”; corresponding `*_WALK_PENDING` omits `CounterMask`, so it counts outstanding walks each cycle.
  - `SampleAfterValue` is consistently present, implying intended sampling defaults for perf.
- Dependencies/integration:
  - Tiger Lake metrics consume these names directly for TLB-latency, page-walk, and big-footprint analyses in `tgl-metrics.json`.
  - All entries are core PMU events with conventional `Counter` slots `0,1,2,3`, unlike the uncore files.
- Risks:
  - `WALK_ACTIVE` vs `WALK_PENDING` semantics are similar-looking but materially different in formulas.
  - `WALK_COMPLETED` counts completed walks regardless of fault outcome, so it is not a pure “successful translation” count.
  - The file exposes demand load/store and code fetch separately; collapsing them in analysis would lose meaning.
- Study notes:
  - This file is a clean example of perf’s raw-event layer supporting later “fraction of cycles” derived metrics.
  - The page-size split is especially important because the Tiger Lake metric formulas attribute 4K vs huge-page costs separately.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/cache.json`

- Purpose: Westmere EP/DP raw cache, offcore, memory-retire, and store-block event catalog. It spans L1/L2 behavior, precise retired memory events, outstanding offcore requests, and a very large OFFCORE_RESPONSE filter matrix.
- Important symbols/configuration:
  - Core cache events cover `L1D.*`, `L1I.*`, `L2_*`, `LONGEST_LAT_CACHE.*`, `STORE_BLOCKS.*`, and `SQ_MISC.*`.
  - Precise events use `PEBS: "1"` or `PEBS: "2"`; thresholded latency events program `MSRIndex: 0x3F6` with different `MSRValue`s.
  - OFFCORE response events use paired event codes `0xB7, 0xBB` plus paired MSRs `0x1a6,0x1a7`; the real selector is the `MSRValue` bitmask encoded per request/response combination.
  - Outstanding request events are counter-0-only, with `CounterMask: "1"` variants for “not empty” cycle counting.
- Dependencies/integration:
  - This file is effectively the architecture-specific ABI for Westmere perf event names. Higher-level metrics or tools can compose from these symbolic names without hardcoding MSR masks.
  - `SampleAfterValue` values vary widely and encode intended sampling density per event class.
- Risks:
  - The OFFCORE_RESPONSE block is mechanically dense; name/MSR mismatches would be hard to detect manually.
  - There is a visible documentation/name swap around `PF_IFETCH` and `PF_RFO`: descriptions say one request type while `EventName` encodes the other, which is a concrete review risk.
  - Counter availability is uneven: many events are generic-counter-capable, but some are fixed to counter `0` or `3`, affecting schedulability.
  - PEBS threshold events depend on sideband MSR programming, so event-name compatibility alone is insufficient.
- Study notes:
  - Treat this as several subcatalogs in one file: cache-local events, precise retired memory events, outstanding offcore events, and OFFCORE_RESPONSE filter templates.
  - The OFFCORE_RESPONSE section is valuable for understanding perf’s encoding model for request/response matrices on older Intel CPUs.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/counter.json`

- Purpose: declares the Westmere EP/DP core PMU counter inventory.
- Important symbols/configuration:
  - `Unit: "core"`.
  - `CountersNumFixed: "4"`.
  - `CountersNumGeneric: "4"`.
- Dependencies/integration:
  - This is scheduling/capacity metadata for perf; it explains why many Westmere events in `cache.json` target counters `0..3` and why fixed-counter assumptions can exist elsewhere.
- Risks:
  - Counter pressure is high on this microarchitecture: only four generic counters means many multi-event analyses will multiplex.
  - Any mismatch between this metadata and event files would distort grouping/schedulability decisions.
- Study notes:
  - Small file, but it is the hardware-capability context needed to interpret the rest of the Westmere PMU catalog.
