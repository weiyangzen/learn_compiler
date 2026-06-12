# Chunk Research: chunk_9f47a43004dd_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-interconnect.json`
Line range: 6282-11954

## Scope

This chunk is a middle slice of the Cascade Lake X perf PMU event database for uncore interconnect events. The visible records are JSON objects for the `M3UPI` unit, which `tools/perf/pmu-events/jevents.py` maps to the Linux PMU name `uncore_m3upi`.

The range starts inside the object for `UNC_M3UPI_M2_BL_CREDITS_EMPTY.IIO5_NCB`: line 6281, containing its `BriefDescription`, is outside the requested range, while the rest of that object is visible. The range ends inside the object for `UNC_M3UPI_VN0_CREDITS_USED.NCS`: its `UMask`, `Unit`, and closing braces are after line 11954. Treat this report as describing the visible slice, not a standalone JSON document.

The chunk contains 520 visible `EventName` fields. All complete records with a visible `Unit` field use `M3UPI`; 496 visible records specify counters `0,1,2`, and 24 specify counter `0`. Most records are marked `Experimental: "1"` and `PerPkg: "1"`.

## APIs And Data Defined

This file defines data consumed by the perf PMU event generation pipeline, not C functions. Each JSON object describes one event alias that becomes a `struct pmu_event` entry in generated perf tables. The important fields visible here are:

- `EventName`: public perf event alias, later lowercased by `jevents.py`; examples include `UNC_M3UPI_RxC_ARB_LOST_VN0.AD_REQ`, `UNC_M3UPI_TxC_AD_ARB_FAIL.VN0_REQ`, and `UNC_M3UPI_UPI_PEER_AD_CREDITS_EMPTY.VN0_REQ`.
- `EventCode`: the base PMU event selector, converted into `event=<hex>` in generated event strings.
- `UMask`: optional unit mask, converted into `umask=<hex>` when nonzero.
- `Unit`: `M3UPI`, mapped by the generator to `uncore_m3upi`.
- `Counter`: counter constraints, mainly `0,1,2` with a small set of `0`-only events.
- `BriefDescription` and `PublicDescription`: short and long user-facing descriptions used by `perf list` and Python perf bindings.
- `PerPkg`: package-scoped aggregation flag in the generated `struct pmu_event`.
- `Experimental`: metadata used by the PMU events tooling and metric helpers to identify experimental events.

The visible event families are all `UNC_M3UPI_*` aliases. Major groups include:

- M2 and UPI-peer credit exhaustion: `UNC_M3UPI_M2_BL_CREDITS_EMPTY`, `UNC_M3UPI_UPI_PEER_AD_CREDITS_EMPTY`, and `UNC_M3UPI_UPI_PEER_BL_CREDITS_EMPTY`.
- Ring activity and backpressure: multi-slot receive, horizontal and vertical ring bounces, sink starvation, source throttling, vertical ring in-use events for AD/AK/BL/IV, and TxR horizontal/vertical insert, occupancy, full, non-empty, bypass, NACK, starvation, and ADS-used events.
- Receive C-box style pipeline events: arbitration lost, no AD request, no credit, collision, credit occupancy, non-empty cycles, flit generation/sent/not-sent/held, inserts, occupancy, packing misses, SMI3 prefetch, and VNA credit activity.
- Receive ring events: busy-starved, bypass, credit-starved, inserts, and occupancy.
- Transmit C-box queues and arbitration: AD/AK/BL flit queue inserts, occupancy, cycles non-empty, bypass, AD/BL arbitration failures, snoop filter groups, and speculative arbitration conditions.
- Explicit horizontal-credit stalls: `UNC_M3UPI_STALL_NO_TxR_HORZ_CRD_*` for AD/BL agent groups.
- VN0 credit-use accounting begins at the end of the chunk with `UNC_M3UPI_VN0_CREDITS_USED.NCB` and the partial `NCS` record.

## Control Flow

There is no executable control flow in this JSON chunk. Runtime behavior is indirect:

1. The perf build runs the PMU events generator over architecture JSON files.
2. `jevents.py` parses each object, lowercases `EventName`, maps `Unit: "M3UPI"` to `uncore_m3upi`, and builds event encoding strings from `EventCode` plus optional fields such as `UMask`.
3. Generated tables expose the events through APIs declared in `tools/perf/pmu-events/pmu-events.h`, including `pmu_events_table__for_each_event`, `pmu_events_table__find_event`, and `pmu_events_table__num_events`.
4. Perf commands such as `perf list` and event parsing code can resolve these aliases against actual uncore PMUs.

Bad data in this chunk changes later control flow by making an event unfindable, matching it to the wrong PMU, or programming a different hardware selector/mask than the alias name and description promise.

## State And Data Effects

The chunk has no mutable state and performs no direct hardware access. Its records describe hardware counter programming for the `uncore_m3upi` PMU:

- `EventCode` and `UMask` determine the values perf programs into PMU event select/config fields.
- `Counter` constrains which hardware counters can count an event.
- `PerPkg` marks these as package-level uncore events, affecting aggregation and display behavior.
- The AD/AK/BL/IV channel suffixes, VN0/VN1 suffixes, and REQ/RSP/SNP/WB/NCB/NCS message-class suffixes define how users select traffic classes and bottlenecks.
- Occupancy and cycles-non-empty events are state-duration counters; insert, flit, credit-used, collision, NACK, bypass, starvation, and arbitration-failure events are activity or condition counters.

Because this is performance-monitoring metadata, the data effects are observability-oriented. Incorrect definitions would not normally change kernel data structures directly, but they can produce misleading perf measurements or failed event setup.

## Dependencies

- The surrounding JSON array in `uncore-interconnect.json` must remain syntactically valid across chunk boundaries.
- `sources/linux/tools/perf/pmu-events/jevents.py` defines the field-to-generated-table mapping. In particular, `Unit` maps to a PMU name, `EventName` maps to `struct pmu_event.name`, descriptions map to `desc`/`long_desc`, `PerPkg` maps to `perpkg`, and `EventCode`/`UMask` map to the event encoding string.
- `sources/linux/tools/perf/pmu-events/pmu-events.h` declares the generated table structures and iteration/find APIs that expose these records.
- `sources/linux/tools/perf/tests/pmu-events.c` and parse-event tests exercise generated PMU event tables and alias lookup behavior.
- The actual availability of `uncore_m3upi` depends on the x86 uncore PMU driver and platform PMU discovery; this JSON only supplies model-specific aliases.
- Similar `M3UPI` definitions exist in neighboring Intel server model directories such as `skylakex`, so manual changes should be checked against shared naming and event-code conventions.

## Risks And Invariants

- The first and last records are partial in this chunk. Chunk-local validation must not treat the missing first `BriefDescription` line or missing final `UMask`/`Unit`/closing syntax as defects in the source file.
- Alias names, event codes, and masks must remain aligned. A copied `UMask` under the wrong suffix would compile and list correctly but count the wrong traffic class.
- `Unit: "M3UPI"` is the only link from these aliases to `uncore_m3upi`; changing it changes PMU matching.
- `Counter: "0"` events have stricter scheduling constraints than `Counter: "0,1,2"` events. Accidentally widening or narrowing this field can make perf accept impossible groups or reject valid ones.
- Several related records share an `EventCode` and differ only by `UMask`. Duplicate event codes are expected within a family and should not be flagged without comparing masks and suffix semantics.
- Some records have no visible `PublicDescription` or no `UMask`; this can be intentional for base events such as source-throttle style records, but it requires comparison with adjacent chunks or vendor source data before editing.
- The file uses long prose descriptions containing semicolon-separated generic and class-specific descriptions. Reformatting that changes escaping or punctuation can alter generated help text.
- These events are marked experimental. Metrics or documentation using them should account for potential instability in semantics or availability.

## Unresolved Cross-Chunk References

- Lines before 6282 contain the beginning of the `UNC_M3UPI_M2_BL_CREDITS_EMPTY` family, including the missing `BriefDescription` for the first visible object and earlier IIO masks.
- Lines after 11954 contain the remainder of `UNC_M3UPI_VN0_CREDITS_USED.NCS`, additional `VN0_CREDITS_USED` variants, later `M3UPI` records if any, and subsequent uncore-interconnect units.
- The full JSON array opening/closing and neighboring units such as earlier IRP records and later UBOX records are outside this chunk.
- Hardware-level meanings for some abbreviations are only inferable from descriptions here: AD/AK/BL/IV rings, VN0/VN1 virtual networks, REQ/RSP/SNP/WB/NCB/NCS classes, AG0/AG1 agent groups, and TxR/RxC/RxR internal queues need the vendor uncore documentation or adjacent generated data for authoritative expansion.
- Runtime validation of whether every alias can be scheduled on Cascade Lake X requires generated perf tables and an available matching uncore PMU, which are outside this data-only slice.
