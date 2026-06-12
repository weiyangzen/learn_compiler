# Chunk Research: chunk_596b22ff5466_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json`
Line range: 1-6627

## Scope

This chunk is the opening slice of the Ice Lake Xeon uncore interconnect PMU event JSON used by Linux `perf`. It starts the top-level JSON array and contains data records for symbolic uncore events, not executable code.

The visible range defines 643 complete event records and then starts one additional record at the boundary. The complete records cover the IRP unit first, then a large part of the M2M unit. The chunk begins with `UNC_I_CACHE_TOTAL_OCCUPANCY.ANY` and the first IRP clock/coherency/FIFO/transaction groups, switches to M2M at `UNC_M2M_AG0_AD_CRD_ACQUIRED0.TGR0`, and ends after line 6627 with only the `EventCode` field of the next `UNC_M2M_TxR_HORZ_NACK.BL_UNCRD` record visible.

This range is not standalone valid JSON because the top-level array continues beyond the chunk and the final visible object is incomplete.

## APIs And Data Defined

- The public surface is perf PMU event metadata keyed mainly by `EventName`. Users and perf internals consume these names as aliases for raw event encodings.
- Each complete record names an event and supplies some subset of `BriefDescription`, `Counter`, `EventCode`, `EventName`, `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`.
- The chunk has 643 complete `EventName` entries. Of those complete records, 73 have `Unit: "IRP"` and 570 have `Unit: "M2M"`.
- Counter constraints are regular by unit: IRP events use counters `0,1`; M2M events use counters `0,1,2,3`. The partial boundary record also shows `Counter: "0,1,2,3"`.
- All complete records are package-scoped through `PerPkg: "1"`.
- 620 complete records are marked `Experimental: "1"`, so most visible M2M and IRP events are exposed as experimental metadata.
- 549 complete records carry a `UMask`; events without `UMask` rely on the base `EventCode` alone.
- 309 complete records carry `PublicDescription`. Others expose only a brief description or, in a few generated-looking cases, no brief description in the visible line range.
- This chunk does not define metrics: no `MetricName`, `MetricExpr`, `ScaleUnit`, `SampleAfterValue`, `EdgeDetect`, `Invert`, `AnyThread`, or related metric/event modifier fields appear in lines 1-6627.

Major visible event families include:

- IRP cache and coherency events: `UNC_I_CACHE_TOTAL_OCCUPANCY`, `UNC_I_CLOCKTICKS`, `UNC_I_COHERENT_OPS`, `UNC_I_IRP_ALL`, `UNC_I_MISC0`, and `UNC_I_MISC1`.
- IRP queue and transaction events: FAF, P2P, snoop response, inbound/outbound transactions, TxC queue inserts/occupancy/full cycles, TxR2 credit stalls, and TxS data/request occupancy.
- M2M agent credit events: `UNC_M2M_AG0_*` and `UNC_M2M_AG1_*` AD/BL credit acquired and occupancy groups, split across transgressor masks such as `TGR0` through `TGR10`.
- M2M direct routing and directory events: direct-to-core/direct-to-UPI overrides or not-taken reasons, directory hit/lookup/miss/update, tag hit/miss, tracker inserts/full/not-empty/occupancy.
- M2M memory traffic events: `UNC_M2M_IMC_READS` and `UNC_M2M_IMC_WRITES`, including aggregate, channel-specific, normal/isochronous, DDR-as-cache, DDR-as-memory, PMM, and TGR variants.
- M2M prefetch CAM events: inserts, occupancy, cycles full/not-empty, deallocs, demand drops, merge/no-merge, response miss, RxC activity, and per-channel drop reasons.
- M2M ring, RxC/RxR, scoreboard, and stall events: ring bounce/starvation/throttle counters, receive queue inserts/occupancy/bypass/credit-starved/busy-starved groups, scoreboard accepts/rejects, and horizontal credit stall groups.
- M2M TxC and horizontal TxR egress events: AD/AK/AKC/BL credit, cycles, inserts, occupancy, no-credit stalls, horizontal ADS used, bypass, cycles full/not-empty, inserts, and the beginning of horizontal NACK records.

## Control Flow

There is no runtime control flow inside this chunk. It is declarative JSON data.

The consuming flow is:

1. `tools/perf/pmu-events/jevents.py` reads architecture PMU JSON files while building `pmu-events.c`.
2. For each JSON object, `EventCode` is parsed as the base `event=...` value, and nonzero fields such as `UMask` are appended to the perf event string as `umask=...`.
3. `EventName` is lowercased for the generated event name, descriptions are carried into the generated table, and `Unit` is converted into a Linux PMU name. Units not in the special mapping table become `uncore_<unit.lower()>`, so the visible `IRP` and `M2M` units map by default to `uncore_irp` and `uncore_m2m`.
4. The generated `pmu-events.c` is compiled into perf. At runtime, perf selects the `icelakex` table using `arch/x86/mapfile.csv` and exposes the events through commands such as `perf list` and `perf stat -e <event>`.

This chunk therefore affects control flow indirectly: bad metadata can make perf generate the wrong event alias, target the wrong uncore PMU, use an invalid counter set, or encode the wrong event/umask pair.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes.
- The generated perf tables derived from this data become static event metadata in the perf binary.
- Runtime state affected by consumers is hardware PMU programming for Ice Lake Xeon uncore interconnect units.
- IRP events observe I/O coherency tracker state: outstanding inbound read/write occupancy, coherent operations, FAF/P2P queues, snoop responses, inbound/outbound inserts, and TxC/TxS/TxR pressure.
- M2M events observe common mesh stop and memory-side interconnect state: agent credits, directory outcomes, IMC read/write classification, PMM/distress behavior, prefetch CAM activity, receive/transmit queue pressure, ring traffic, scoreboard behavior, and horizontal egress NACKs.
- `PerPkg: "1"` means these events are intended for package-level aggregation rather than per-core counting.
- `Counter` restricts which hardware counters can legally count a given event. Violating these constraints in generated aliases or user selection can produce invalid or misleading perf configurations.

## Dependencies

- `sources/linux/tools/perf/pmu-events/README` describes the data contract: JSON topic files are consumed by `jevents` to generate `pmu-events.c`, which is then compiled into perf.
- `sources/linux/tools/perf/pmu-events/jevents.py` is the direct parser/generator for fields visible here, including `EventName`, `BriefDescription`, `PublicDescription`, `Unit`, `PerPkg`, `EventCode`, and `UMask`.
- `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` maps CPUID pattern `GenuineIntel-6-6[AC]` to the `icelakex` PMU event directory, so this file participates in the Ice Lake Xeon event table.
- Perf display paths such as `sources/linux/tools/perf/builtin-list.c` can emit these generated event fields for `perf list` style output.
- Correctness depends on the Linux uncore PMU drivers exposing PMU names and event encodings compatible with this JSON, especially the default `uncore_irp` and `uncore_m2m` names inferred from `Unit`.
- The rest of `uncore-interconnect.json` is part of the same JSON array and must be considered for full-file validity and full event-family coverage.

## Risks And Invariants

- The primary invariant is exact event encoding fidelity. `EventCode` plus optional `UMask` must match the hardware event contract for Ice Lake Xeon uncore units.
- `EventCode` casing varies, for example `0x0F` and `0x0f`. `jevents.py` parses both numerically, so normalization is safe for generated encodings, but textual checks should not treat casing differences as distinct event codes.
- Several groups intentionally share an `EventCode` and differ only by `UMask`. Duplicate event codes are expected and must not be deduplicated without preserving masks and names.
- Aggregate masks such as `ALL`, `ALLCH`, `AD_ALL`, and `BL_ALL` combine component masks. Validators should allow masks like `0x11` or `0x44` to represent credited plus uncredited subchannels.
- Some generated descriptions are sparse or repetitive, and many entries lack `PublicDescription`. Consumers must tolerate missing long descriptions.
- `Experimental: "1"` is common in this chunk. UI or scripting consumers may filter experimental events, so changing this flag can materially change event visibility.
- `Unit` controls PMU-name generation. A typo in `IRP` or `M2M` would likely generate a different `uncore_*` PMU name and make aliases unusable on real systems.
- The chunk boundary splits a JSON object. Counting fields naively across lines 1-6627 gives one extra `Counter`/`EventCode` without a matching visible `EventName`, which is a chunking artifact rather than necessarily a source-file defect.
- Because this is data consumed at build time, syntax errors anywhere in the full JSON file can break perf's generated PMU event table even though this chunk has no executable code.

## Unresolved Cross-Chunk References

- The record beginning at lines 6624-6627 is incomplete in this chunk. Its visible fields describe `CMS Horizontal Egress NACKs : BL - Uncredited`, but its `EventName`, `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, `Unit`, closing brace, and comma are outside the requested range.
- The rest of `UNC_M2M_TxR_HORZ_NACK` continues after this chunk, including at least the missing `BL_UNCRD` fields and likely the `IV` variant visible in the following lines of the full file.
- Later portions of `uncore-interconnect.json` contain additional M2M and other uncore interconnect families needed for a complete per-file report.
- The full JSON array closing bracket is outside this chunk, so full-file parse validity cannot be established from this slice alone.
- Hardware-level definitions for the uncore IRP and M2M PMUs are outside this JSON file; this chunk documents the perf metadata but cannot prove the kernel PMU driver accepts every visible encoding.
