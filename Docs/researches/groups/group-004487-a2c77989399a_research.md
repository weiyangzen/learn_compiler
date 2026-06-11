## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/other.json`

Purpose: small Granite Rapids core-PMU event table for assorted assists, interrupt delivery, offcore streaming-write responses, and queue-full backpressure. It is declarative data, not executable logic.

Important symbols/configuration:
- Common schema fields: `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, optional `CounterMask`, `MSRIndex`, `MSRValue`, `PublicDescription`.
- `ASSISTS.*` uses `EventCode 0xc1` with different `UMask` values to separate broad hardware assists from page faults.
- `HW_INTERRUPTS.*` uses `EventCode 0xcb` for received, masked, and pending+masked interrupt counts.
- `OCR.STREAMING_WR.ANY_RESPONSE` is notable because it spans `EventCode: "0x2A,0x2B"` and requires MSR programming (`0x1a6,0x1a7` with `0x10800`), so the JSON encodes extra offcore-response filter state.
- `XQ.FULL_CYCLES` adds `CounterMask: "1"` to count active cycles where uncore request queues cannot accept more work.

Dependencies:
- Depends on perf’s PMU-events JSON loader understanding Intel-specific fields like multi-event `EventCode`, offcore response MSR filters, and `CounterMask`.
- Event semantics depend on Granite Rapids core PMU encodings and available counters (`0-7`, or narrower for OCR/XQ).

Integration role:
- Supplies a narrow “miscellaneous” event group that complements larger pipeline/cache tables.
- The OCR and XQ entries are especially relevant for diagnosing memory-system response behavior and uncore admission pressure from core-side measurements.

Risks:
- `ASSISTS.HARDWARE` is intentionally broad and overlaps many mechanisms; it is easy to over-interpret without pairing it with narrower assist events.
- OCR encoding is fragile: wrong MSR programming would silently change meaning.
- Mixed counter availability (`0-3` vs `0-7`) means generic tooling must honor per-event counter constraints.

Study notes:
- Treat this file as a set of special-case observability hooks rather than a comprehensive domain.
- The extra MSR fields are the main pattern to remember; they distinguish filter-driven events from simple `EventCode`/`UMask` events.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/pipeline.json`

Purpose: primary Granite Rapids core-pipeline event catalog. It covers arithmetic unit activity, branch retirement and misprediction, clocks, stall/bound signals, decode/LSD behavior, retirement, Topdown slots, and uop flow.

Important symbols/configuration:
- Architectural fixed-counter aliases appear explicitly: `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `CPU_CLK_UNHALTED.REF_TSC`, `TOPDOWN.SLOTS`. Programmable counterparts exist as `*_P` events.
- Branch families are dense and systematic:
  - `BR_INST_RETIRED.*` on `0xc4`
  - `BR_MISP_RETIRED.*` on `0xc5`
  - “`*_COST`” variants add PEBS-oriented latency semantics and sometimes `RetirementLatencyMin/Mean/Max`.
- Clocking/wait-state events distinguish core cycles, reference cycles, distributed-per-hyperthread cycles, and low-power wait states (`C01`, `C02`, `C0_WAIT`, `PAUSE`).
- Stall/bound families use `CounterMask`, `Invert`, and `EdgeDetect` heavily:
  - `CYCLE_ACTIVITY.*`
  - `EXE_ACTIVITY.*`
  - `INT_MISC.*`
  - `RS.EMPTY*`
  - `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, `UOPS_RETIRED.*`
- Some events require auxiliary MSR filters, e.g. `INT_MISC.UNKNOWN_BRANCH_CYCLES` and `UOPS_RETIRED.MS` via `MSRIndex: 0x3F7`.
- Topdown events are present both as denominator (`TOPDOWN.SLOTS`/`SLOTS_P`) and category numerators (`BACKEND_BOUND_SLOTS`, `BAD_SPEC_SLOTS`, `BR_MISPREDICT_SLOTS`, `MEMORY_BOUND_SLOTS`).

Dependencies:
- Depends on perf handling Intel PMU JSON fields beyond base encodings: PEBS precision metadata, fixed vs programmable counter distinctions, `CounterMask`, `Invert`, `EdgeDetect`, and MSR setup.
- Semantics depend on SMT-aware distribution rules described in the `PublicDescription` fields for several clock/topdown events.

Integration role:
- This is the central performance-analysis table for core execution on Granite Rapids.
- It enables both low-level counter collection and higher-level derived workflows such as IPC, branch-cost analysis, load/store pressure diagnosis, and Topdown Microarchitecture Analysis.

Risks:
- Some names are near-duplicates with different counting domains (`THREAD` vs `THREAD_P`, `REF_TSC` vs `REF_TSC_P`, `SLOTS` vs `SLOTS_P`); misuse will skew ratios.
- PEBS “cost” events fire on the instruction after the mispredicted branch, not the branch itself; consumers must interpret samples carefully.
- Counter constraints vary widely; several events are limited to counters `0-3` or even `0` only.
- `Invert`/`EdgeDetect` events are easy to misread because they count transitions or absence conditions, not raw occurrences.

Study notes:
- Read this file by families, not linearly: branches, clocks, stall/bound, Topdown, uop lifecycle.
- The JSON doubles as a microarchitecture glossary: many `PublicDescription` fields document intended ratio numerators/denominators and PEBS behavior.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-cache.json`

Purpose: very large uncore cache/home-agent PMU table for Granite Rapids. It defines events for CHA/CHACMS units, LLC lookups/victims, snoop filter activity, directory traffic, distress/throttle signals, request classes, TOR inserts, and TOR occupancy, including many local/remote and DDR/PMM/CXL splits.

Important symbols/configuration:
- Uncore-specific schema adds `Unit` and `PerPkg`; many events also use `PortMask` or extremely wide `UMask` values that encode compound filters.
- Units visible here:
  - `CHACMS` for CMS-attached CHA support logic.
  - `CHA` for cache/home-agent events.
- Major event families:
  - `UNC_CHA_LLC_LOOKUP.*`: lookup classification by request type, locality, hit/miss, read/prefetch/RFO/write, remote snoops.
  - `UNC_CHA_LLC_VICTIMS.*`: victimized lines by locality and coherence state.
  - `UNC_CHA_REQUESTS.*`: read/write/INVITOE request volumes split local vs remote.
  - `UNC_CHA_TOR_INSERTS.*` and `UNC_CHA_TOR_OCCUPANCY.*`: extremely detailed transaction tracking and residency for IA, IO, remote traffic, opcode classes, hit/miss, locality, DDR/PMM/CXL targets.
  - `UNC_CHA_REMOTE_SF.*`, `UNC_CHA_SF_EVICTION.*`, `UNC_CHA_DIR_*`: snoop-filter and directory behavior.
  - `UNC_CHA_DISTRESS_ASSERTED.*` and related CMS events: congestion/throttling signals.
- Several entries are marked `Experimental: "1"`, signaling unstable or not fully validated interfaces.
- The same logical filters often appear in both insert and occupancy forms with identical `UMask` values but different `EventCode` (`0x35` vs `0x36`), implying count-vs-residency duals.

Dependencies:
- Depends on perf uncore PMU support for per-package aggregation and unit scoping.
- Depends on consumers understanding that these `UMask` values are not simple 8-bit masks; many are composite filter encodings over opcode/source/home/hit/memory-type dimensions.
- Event meaning is tightly coupled to CHA/TOR/CXL/DDR/PMM hardware taxonomy.

Integration role:
- This file is the main uncore cache/coherency telemetry source for Granite Rapids.
- It bridges core-generated traffic, IO traffic, remote-socket traffic, and CXL-attached memory behavior into a unified PMU vocabulary.
- The TOR insert/occupancy pairing supports both throughput and queue-pressure analysis at the home-agent level.

Risks:
- The file is highly filter-dense; small changes to a hex `UMask` can completely change the selected traffic class.
- Many event names differ only by one qualifier (`LOCAL`, `REMOTE`, `DDR`, `PMM`, `CXL_ACC`, `HIT`, `MISS`), making copy/paste or selection mistakes likely.
- `Experimental` markers suggest some events may change or may need cautious validation before using them in stable tooling.
- Occupancy events are restricted to counter `0` in many cases, which creates multiplexing pressure for complex studies.

Study notes:
- Best read as a taxonomy:
  1. unit-level clocks/distress,
  2. LLC lookup/victim/request summaries,
  3. snoop filter/directory details,
  4. TOR inserts,
  5. TOR occupancy mirrors.
- The insert/occupancy symmetry is the key structural pattern in the file.
- CXL coverage is embedded inside CHA traffic classification, not isolated to a separate unit here.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-cxl.json`

Purpose: minimal uncore CXL PMU table for Granite Rapids, covering one clock event and two buffer/allocation events across distinct CXL-related units.

Important symbols/configuration:
- Units are `B2CXL`, `CXLCM`, and `CXLDP`, each with one event in this subset.
- `UNC_B2CXL_CLOCKTICKS` is a per-package clock/tick baseline event with `PortMask`.
- `UNC_CXLCM_RxC_PACK_BUF_INSERTS.MEM_DATA` counts allocations into a memory-data packing buffer and is limited to counters `4-7`.
- `UNC_CXLDP_TxC_AGF_INSERTS.M2S_DATA` counts allocations into an M2S data AGF and is limited to counters `0-3`.

Dependencies:
- Depends on perf uncore unit selection and per-package aggregation.
- Counter ranges are unit/event specific, so scheduling logic must respect asymmetric availability.

Integration role:
- Complements the much larger CHA/CXL coverage in `uncore-cache.json` with standalone CXL fabric datapath/control-unit counters.
- Provides coarse observability into CXL transport-side buffering rather than cache/home-agent transaction classes.

Risks:
- Very sparse coverage in this file means consumers may assume broader CXL visibility than is actually defined here.
- Non-overlapping counter sets (`0-3` vs `4-7`) matter if a session tries to combine both events on the same PMU block.

Study notes:
- This subset looks intentionally foundational: one timing event plus one receive-buffer and one transmit-buffer allocation event.
- Use it as a unit map for where dedicated CXL PMU support exists outside the CHA-centric uncore tables.
