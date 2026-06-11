## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-interconnect.json`
- Purpose: Granite Rapids uncore interconnect PMU catalog spanning multiple units in one file: `B2CMI`, `B2HOT`, `B2UPI`, `IRP`, `MDF`, `UPI`, and `UBOX`.
- Important schema/symbols: each record uses `EventName`, `EventCode`, `Counter`, `Unit`, usually `PerPkg: "1"`, often `UMask`; some entries add `Experimental`, `PublicDescription`, or specialized aliases like `.EGRESS`, `.CLEAN`, `.DIRTY`, `.HIT_X2A`.
- Notable content groups: `B2CMI` dominates with directory hit/miss/update state transitions, IMC read/write traffic, tag hit/miss, tracker/prefetch CAM occupancy/insertions; `UPI` models Rx/Tx header matches, flits, power-state cycles, and Rx queue occupancy; `IRP` and `MDF` cover queue inserts/bypass/occupancy; `UBOX` covers received interrupt/message classes.
- Dependencies/integration role: this is data, not executable logic; it feeds perf’s x86 PMU-event database so users can resolve symbolic event names into raw encodings for Granite Rapids uncore interconnect blocks.
- Risks: many event families reuse the same `EventCode` with different `UMask` values; occupancy vs count semantics are mixed in one namespace; many entries are `Experimental`; some descriptions contain vendor typos/inconsistencies (`d2k`, `cisgress`, `B2HOT` clockticks wording), so interpretation should follow encoding fields first and prose second.
- Study notes: read by unit, not alphabetically; treat `Counter` restrictions and `PerPkg` as part of ABI; watch alias-like duplicates where names differ but encoding matches or nearly matches, especially around direct-to-core/UPI and UPI flit/header match events.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-io.json`
- Purpose: Granite Rapids integrated I/O (`IIO`) PMU definitions for PCIe/device traffic, completion buffers, peer/device/DRAM request flows, IOMMU activity, page-walk tracker, and outbound queue occupancy.
- Important schema/symbols: beyond `EventCode`/`UMask`, this file heavily uses `PortMask` and `FCMask`; many events have `ALL_PARTS` plus `PART0`-`PART7` variants encoding per-port or per-stack slices.
- Notable content groups: completion-buffer inserts/occupancy (`UNC_IIO_COMP_BUF_*`), CPU-to-device and device-to-CPU data/transaction flows (`*_REQ_BY_CPU`, `*_REQ_OF_CPU`, `*_TXN_*`), IOMMU caches/lookups/fills (`UNC_IIO_IOMMU0..3`), outstanding-request queues, and target classification via `UNC_IIO_NUM_REQ_OF_CPU_BY_TGT.*`.
- Dependencies/integration role: this is perf PMU metadata for the `IIO` unit; perf can expose symbolic events with stack/port masks instead of requiring raw event programming.
- Risks: directionality is easy to misread because `BY_CPU` vs `OF_CPU` names are subtle; counters are constrained differently by family (`0,1`, `2,3`, or all four); one deprecated alias has a misspelling (`OUSTANDING`), and several descriptions are placeholders (`"-"`), so name/encoding are more reliable than prose.
- Study notes: compare `EventCode` together with `PortMask`/`FCMask`, not `EventCode` alone; the `ALL_PARTS` forms are aggregate masks, while `PARTn` entries expose individual slices; occupancy events usually live on restricted counters and should not be mixed conceptually with transaction-count events.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-memory.json`
- Purpose: Granite Rapids integrated memory controller (`IMC`) PMU catalog covering DRAM command traffic, subchannel CAS activity, read/write queue behavior, refresh/power/throttle states, and DIMM/rank-specific residency counters.
- Important schema/symbols: units are uniformly `IMC`; common fields are `EventCode`, `UMask`, `Counter`, `PerPkg`; naming encodes topology such as `SCH0/SCH1`, `PCH0/PCH1`, `DIMM0/1`, and `RANK0..3`.
- Notable content groups: activate/precharge/CAS events, `RDB` and `RPQ/WPQ` insert/occupancy events, refresh-rate and MR4 thermal-refresh controls, powerdown/self-refresh cycles, and DIMM throttle-state counters.
- Dependencies/integration role: this JSON supplies perf’s raw IMC event definitions for Granite Rapids, letting memory-traffic tools use stable symbolic names for channel/subchannel instrumentation.
- Risks: some descriptions are ambiguous or weak (`Precharge due to (?)`); many entries are `Experimental`; occupancy events often omit `UMask` and are distinguished mainly by `EventCode`; subchannel/pseudochannel naming can be confused if `SCH*` and `PCH*` are not tracked carefully.
- Study notes: separate command counters from queue occupancy counters; `RD_UNDERFILL` and related variants deserve special attention because they split demand-like traffic further than the broad `RD`/`WR` groups; `PCH0/PCH1` aggregates are not interchangeable with `SCHx_PCHy` leaf events.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-power.json`
- Purpose: Granite Rapids power-control-unit (`PCU`) PMU definitions for package-level clock, thermal/power frequency limiting, frequency-transition time, package C-state residency, core C-state occupancy, and PROCHOT activity.
- Important schema/symbols: all events are package-wide (`PerPkg: "1"`, `Unit: "PCU"`); most are cycle/residency style counters without `UMask`; `UNC_P_CLOCKTICKS` is the timing baseline.
- Notable content groups: strongest-limit cycle counters (`THERMAL`, `POWER`), transition cycles, package residency in `C2E`/`C6`, occupancy of cores in `C0/C3/C6`, and internal/external PROCHOT cycle counters.
- Dependencies/integration role: this file acts as the perf event-name database for the PCU block on Granite Rapids, enabling system-level power and idle-state profiling.
- Risks: descriptions explicitly mix “cycles” and “count entrances with edge detect” guidance, so raw totals are easy to misinterpret; most interesting events are marked `Experimental`; per-package scope means these are unsuitable for thread- or core-local attribution.
- Study notes: `CLOCKTICKS` is the natural denominator for residency ratios; occupancy events represent average cores in state over time, not event counts; package C-state residency excludes transition time per the descriptions.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/virtual-memory.json`
- Purpose: core PMU event definitions for TLB and page-walk behavior on Granite Rapids, split into data-load, data-store, and instruction-fetch paths.
- Important schema/symbols: three families share the same structure: `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, and `ITLB_MISSES.*`; fields include `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and sometimes `CounterMask`.
- Notable content groups: `STLB_HIT`, `WALK_COMPLETED` by page size, `WALK_ACTIVE`, and `WALK_PENDING`.
- Dependencies/integration role: these records feed perf’s architectural/core event tables so TLB-walk analysis can use stable symbolic names rather than raw event encodings.
- Risks: `WALK_ACTIVE` and `WALK_PENDING` reuse the same event code and `UMask`, differing by `CounterMask`; that means one measures “cycles with at least one walk” while the other measures occupancy-like outstanding walks, and confusing them will skew latency analysis.
- Study notes: page-size breakdown is explicit for completed walks; only instruction-walk events shown here omit a 1G-specific variant; `SampleAfterValue` suggests intended default sampling periods but is not part of the hardware encoding.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/cache.json`
- Purpose: Haswell core cache/memory PMU catalog covering L1D, L2, LLC/long-latency cache, retired memory uops, offcore requests/outstanding requests, and offcore-response MSR-programmed filters.
- Important schema/symbols: besides normal `EventCode`/`UMask`, this file uses `CounterMask`, `AnyThread`, `PEBS`, `Data_LA`, `Errata`, and for offcore response events `MSRIndex` plus `MSRValue`; `OFFCORE_RESPONSE` uses the special event-select pair `0xB7, 0xBB`.
- Notable content groups: `L1D_PEND_MISS*`, `L2_RQSTS*`, `L2_TRANS*`, `LONGEST_LAT_CACHE*`, `MEM_LOAD_UOPS_*`, `MEM_UOPS_RETIRED*`, `OFFCORE_REQUESTS*`, `OFFCORE_REQUESTS_OUTSTANDING*`, and many canned `OFFCORE_RESPONSE.*` filters for LLC-hit/snoop outcomes.
- Dependencies/integration role: this is a perf event definition file for Haswell core PMUs; it provides both straightforward architectural aliases and higher-level prebuilt offcore-response encodings that require auxiliary MSR programming.
- Risks: several events carry errata tags, so published semantics are qualified; many event families share encodings and differ only by masks or counter modifiers; offcore-response events are ABI-sensitive because the symbolic name implies a paired MSR filter value, not just an event code.
- Study notes: distinguish simple counts from occupancy-style metrics (`CounterMask`-based cycles or outstanding depth); PEBS/Data_LA markers matter for sampling workflows; the canned `OFFCORE_RESPONSE.*` entries are effectively precomposed filter recipes and should be treated differently from ordinary core events.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/counter.json`
- Purpose: counter-capacity metadata for Haswell PMU units rather than event definitions.
- Important schema/symbols: each object names a `Unit` and declares `CountersNumFixed` and `CountersNumGeneric`; visible units are `core`, `CBOX`, `ARB`, and `cbox_0`.
- Dependencies/integration role: this informs perf about counter availability per PMU unit so event scheduling/validation can respect unit-specific hardware limits.
- Risks: numeric typing is inconsistent (`"3"` strings vs bare `1` integer); unit naming mixes generic families and one concrete instance (`cbox_0`), so consumers must not assume uniform naming conventions.
- Study notes: `core` exposes `3` fixed and `4` generic counters, while the listed uncore units are much smaller; `cbox_0` appears to model a special fixed-counter capability separately from generic `CBOX`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/floating-point.json`
- Purpose: Haswell floating-point/vector PMU definitions for AVX instruction usage, FP assists, SIMD move elimination, and AVX/SSE transition assists.
- Important schema/symbols: events use standard `EventCode`/`UMask` plus `CounterMask` for cycle-style assist counting and `Errata` where semantics are qualified.
- Notable content groups: `AVX_INSTS.ALL`, `FP_ASSIST.*`, `MOVE_ELIMINATION.SIMD_*`, and `OTHER_ASSISTS.AVX_TO_SSE` / `SSE_TO_AVX`.
- Dependencies/integration role: perf consumes this as the symbolic event table for Haswell FP/vector analysis.
- Risks: `AVX_INSTS.ALL` is explicitly approximate and may include non-AVX instructions with 256-bit behavior; transition-assist events have errata; assist events mix count semantics and cycle semantics depending on `CounterMask`.
- Study notes: this file is narrow and high-signal for diagnosing vectorization side effects, denorm/assist costs, and transition penalties; the move-elimination pair is useful as a before/after optimization check.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/frontend.json`
- Purpose: Haswell front-end PMU definitions for branch resteers, i-cache behavior, DSB/MITE/MS delivery paths, and front-end under-delivery to the RAT.
- Important schema/symbols: many `IDQ*` events share `EventCode: 0x79` and are differentiated by `UMask`, `CounterMask`, `EdgeDetect`, or `Invert`; several `IDQ_UOPS_NOT_DELIVERED*` events rely on `CounterMask` thresholds.
- Notable content groups: `BACLEARS.ANY`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `ICACHE.*`, `IDQ.*`, `IDQ.MS_*`, and `IDQ_UOPS_NOT_DELIVERED.*`.
- Dependencies/integration role: this JSON is perf metadata for Haswell front-end analysis, turning complex decoder-path encodings into named diagnostics.
- Risks: some names are near-aliases (`ICACHE.IFDATA_STALL` and `ICACHE.IFETCH_STALL` share encoding); errata `HSD135` affects several IDQ-under-delivery metrics; interpreting `IDQ` events requires attention to whether the metric is uops, cycles, switches, or thresholded “cycles with <= N uops delivered”.
- Study notes: read the `IDQ` family as a matrix over source path (`DSB`, `MITE`, `MS`) and measurement style (uops, cycles, occurrences); the front-end starvation metrics are defined by counter modifiers as much as by the base event code.
