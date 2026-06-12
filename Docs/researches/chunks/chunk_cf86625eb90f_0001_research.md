# Chunk Research: chunk_cf86625eb90f_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/uncore-interconnect.json`
Line range: 1-3889

## Scope

This chunk is the opening and majority slice of the Broadwell X uncore interconnect PMU event table used by `tools/perf`. It starts the top-level JSON array and defines hardware event metadata for uncore interconnect monitoring on Intel family/model `GenuineIntel-6-4F`, as selected by `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv`.

The content is declarative JSON data, not executable code. The visible complete event objects cover 395 events across four unit families: 55 `IRP` events, 149 `QPI` events, 150 `R3QPI` events, and 41 `SBOX` events. The range also includes the first field of the next SBOX event at line 3889, but not that event's remaining fields, so this chunk is not standalone valid JSON even though the full source file validates.

The visible event families describe IRP cache/coherency/inbound/outbound request behavior, QPI link-layer and credit behavior, R3QPI ring/QPI routing and credit behavior, and the beginning of SBOX ring-stop and ingress/egress behavior. The chunk ends immediately after the complete `UNC_S_RxR_BYPASS.AK` object and then starts a partial `"Bypass; BL - Bounces"` object whose `EventName`, event code, unit, and mask are outside this requested range.

## APIs And Data

- The public data API is a JSON array of PMU event objects. Each complete object is keyed primarily by `EventName`, `Unit`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `PerPkg`.
- All 395 complete visible events have `EventName`, `Unit`, `Counter`, and `PerPkg`. Most have `EventCode`; clock events such as `UNC_I_CLOCKTICKS` and `UNC_S_CLOCKTICKS` omit it. Many but not all have `UMask` and `PublicDescription`.
- Event names are hierarchical strings such as `UNC_I_TRANSACTIONS.READS`, `UNC_Q_RxL_FLITS_G1.DRS_DATA`, `UNC_R3_VNA_CREDITS_REJECT.SNP`, and `UNC_S_RING_AD_USED.DOWN_EVEN`. The prefix identifies the uncore block, while the suffix names the subevent mask or filter.
- `Unit` maps each event to a Linux perf PMU name through `jevents.py`: `IRP` becomes `uncore_irp`, `QPI` becomes `uncore_qpi`, `R3QPI` becomes `uncore_r3qpi`, and `SBOX` becomes `uncore_sbox`.
- `EventCode` supplies the base `event=...` selector. `UMask` supplies `umask=...` when nonzero. Together these define the encoded event config string generated for perf.
- `PerPkg: "1"` marks the visible events as package-scoped uncore events rather than per-core events.
- `Counter` values are hardware counter-placement metadata such as `"0,1"` for IRP/R3QPI subsets, `"0,1,2,3"` for most QPI/SBOX events, and `"0"` for selected occupancy events. In the currently visible `jevents.py` parser, `Counter` is not converted into a perf event field; it is still important source metadata for compatibility and humans comparing against vendor tables.
- There are no visible metric definitions in this chunk: no `MetricName`, `MetricExpr`, `ScaleUnit`, `MetricGroup`, `Filter`, `PEBS`, `MSRIndex`, or `Errata` keys appear in the requested range.

## Event Coverage

- `UNC_I_*` / `IRP` covers IRP clocks, total cache occupancy, coherent operations, miscellaneous fast path and timeout indicators, RxR ingress insert/full/occupancy events, snoop responses, inbound transactions, TxR stalls, data inserts, and outbound request occupancy.
- `UNC_Q_*` / `QPI` covers QPI clocks, CTO count, direct-to-core spawn success/failure reasons, link power states, Rx/Tx link bypassing, CRC errors, VN0/VN1/VNA credit consumption, cycles-not-empty, flit counts, inserts, occupancy, stall reasons, and TxR credit acquisition/occupancy.
- `UNC_R3_*` / `R3QPI` covers the QPI uclk domain, CBox/home-agent/R2/QPI credit-empty conditions, IOT backpressure/CTS events, R3 ring use by direction and polarity, SBOX credit acquisition/occupancy, egress NACKs, VN0/VN1/VNA credit reject/use/acquisition behavior, and message-class filtering for DRS/HOM/NCB/NCS/NDR/SNP traffic.
- `UNC_S_*` / `SBOX` begins the SBOX section with bounce control, SBOX clocks, fast signal assertion, AD/AK/BL/IV ring-used events, ring bounce and sink-starved counters, RxR busy-starved counters, and the first RxR bypass counters.

## Control Flow

There is no runtime control flow in this source chunk. The control flow is data ingestion by the perf PMU event build tooling:

1. The perf build includes PMU event generation through `sources/linux/tools/perf/Makefile.perf` and the `pmu-events` build directory.
2. `sources/linux/tools/perf/pmu-events/jevents.py` reads architecture JSON files and constructs `JsonEvent` objects.
3. `JsonEvent` lowercases `EventName`, normalizes `BriefDescription` and `PublicDescription`, maps `Unit` to a PMU name, stores `PerPkg`, and builds a config string from `EventCode`, `UMask`, and other recognized event fields.
4. Generated event tables are compiled into perf, where commands such as `perf list` and event resolution can expose or use these Broadwell X uncore events.

The chunk affects runtime behavior indirectly: a user-selected event name resolves to the generated PMU/config metadata, and perf then programs the matching uncore PMU if the kernel exposes the corresponding PMU instance.

## State And Data Effects

- This JSON file has no mutable state and performs no reads or writes by itself.
- Build-time state affected by the file is the generated perf PMU event catalog, including event names, descriptions, PMU names, package-scoped marker, and encoded event/umask values.
- Runtime hardware state is affected only when a user or tool selects one of these generated events. At that point perf programs uncore PMU counters for IRP, QPI, R3QPI, or SBOX devices using the generated event config.
- The data describes counters for occupancy, inserts, credit use/rejects, stalls, bounces, ring use, link states, CRC errors, snoop responses, request classes, and message classes. These are observation points, not software-owned state transitions.
- Some descriptions imply derived usage patterns, such as pairing occupancy and insertion events to calculate average latency or using edge detect to count link power-state entries. The chunk does not itself define those derived metrics.

## Dependencies

- `sources/linux/tools/perf/pmu-events/jevents.py` is the immediate parser/generator dependency. Its `JsonEvent` class consumes `EventName`, `BriefDescription`, `PublicDescription`, `EventCode`, `UMask`, `Unit`, and `PerPkg` from this chunk.
- `sources/linux/tools/perf/Makefile.perf` drives generation of `pmu-events/pmu-events.c` and `libpmu-events.a`, so invalid JSON or unsupported fields can break the perf build or event catalog generation.
- `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` maps `GenuineIntel-6-4F` to the `broadwellx` directory containing this file.
- The Linux kernel's Intel uncore PMU drivers must expose matching PMU names such as `uncore_irp`, `uncore_qpi`, `uncore_r3qpi`, and `uncore_sbox`; otherwise generated events may be listed but not usable on a running system.
- Adjacent Broadwell X PMU JSON files, especially other uncore tables in `sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/`, provide complementary cache, memory, and core events. This file covers only the interconnect-related event families.

## Risks And Invariants

- The full file must remain valid JSON. This chunk alone is intentionally incomplete because the requested range ends inside an event object; tooling must validate the full file, not the chunk.
- `EventName` spelling is an ABI-like user-facing contract. Renaming `UNC_Q_RxL_FLITS_G1.DRS_DATA` or changing case/punctuation changes the perf event name exposed to users after `jevents.py` lowercases it.
- `Unit` spelling is significant because it controls PMU mapping. A typo such as changing `R3QPI` would generate a different PMU name and likely make events unusable.
- `EventCode` and `UMask` are hardware selector values. A single wrong bit can cause perf to count a different uncore condition while still producing a syntactically valid event.
- Descriptions contain several apparent vendor-data quirks, including typos such as `PCIDCAHin5t`, `waitng`, and repeated or Haswell-era wording in some ring descriptions. These should not be casually "fixed" unless checked against the authoritative vendor table, because text updates can hide source provenance differences.
- `Counter` is present throughout the visible chunk but is not evidently consumed by `jevents.py`; relying on perf to enforce those counter lists from generated data would be unsafe without checking downstream support.
- Some event groups use mutually exclusive masks and repeated base event codes. Combining masks manually may not preserve the intended semantics when the descriptions say filters are mutually exclusive or tied to hardware queues.
- Several R3QPI descriptions mention message classes and credit pools. Misinterpreting occupancy-style events as simple counts can lead to incorrect derived analysis.

## Unresolved Cross-Chunk References

- The partial event beginning at line 3888 is unresolved in this chunk. Its remaining fields, including `Counter`, `EventCode`, `EventName`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`, are after line 3889.
- Later lines continue the SBOX section with additional RxR bypass, credit-starved, inserts, occupancy, TxR, and likely remaining unit-family events. Whole-file conclusions about SBOX and UBOX coverage require later chunks.
- The closing bracket of the JSON array is outside this chunk, so this range cannot be parsed independently by JSON tooling.
- Kernel-side PMU driver support and exact PMU instance naming are outside this JSON chunk; this report infers the generated PMU names from `jevents.py` but does not verify runtime kernel registration paths.
- Hardware legality rules beyond `EventCode`, `UMask`, `Counter`, and descriptions are not present here. Constraints such as counter exclusivity, package/socket topology, and whether masks can be combined must be checked against the kernel uncore driver or Intel documentation.
