# Chunk Research: chunk_21bf78ef2363_0003

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json`
Line range: 10854-11088

## Scope

This chunk is the final slice of the Ice Lake Xeon uncore I/O PMU event JSON file. It is data-only perf metadata: no C functions, structs, classes, or executable statements are defined here.

The requested range starts inside the preceding `UNC_M2P_VERT_RING_AD_IN_USE.DN_EVEN` object, showing only its trailing `UMask` and `Unit` fields. The complete objects visible in this range define M2PCIe vertical ring "in use" occupancy events for AD, AKC, AK, BL, IV, and TGC rings, and the chunk ends with the top-level JSON array close.

## APIs And Data Defined

- The public surface is a list of JSON event descriptors consumed by perf's PMU events generator, not callable code.
- Each complete descriptor exposes perf event metadata fields: `BriefDescription`, `Counter`, `EventCode`, `EventName`, `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`.
- All complete descriptors in this chunk use `Counter: "0,1,2,3"`, `Experimental: "1"`, `PerPkg: "1"`, and `Unit: "M2PCIe"`.
- `UNC_M2P_VERT_RING_AD_IN_USE.*` uses event code `0xb0`. The complete visible variants are `DN_ODD` with `UMask 0x8`, `UP_EVEN` with `UMask 0x1`, and `UP_ODD` with `UMask 0x2`; the visible boundary lines also show the tail of the missing `DN_EVEN` variant with `UMask 0x4`.
- `UNC_M2P_VERT_RING_AKC_IN_USE.*` uses event code `0xb4` with four direction/parity variants: `DN_EVEN` `0x4`, `DN_ODD` `0x8`, `UP_EVEN` `0x1`, and `UP_ODD` `0x2`.
- `UNC_M2P_VERT_RING_AK_IN_USE.*` uses event code `0xb1` with the same four direction/parity umasks: `DN_EVEN` `0x4`, `DN_ODD` `0x8`, `UP_EVEN` `0x1`, and `UP_ODD` `0x2`.
- `UNC_M2P_VERT_RING_BL_IN_USE.*` uses event code `0xb2` with the same four direction/parity umasks.
- `UNC_M2P_VERT_RING_IV_IN_USE.*` uses event code `0xb3`, but only has direction variants in this chunk: `DN` `0x4` and `UP` `0x1`. Its description says there is only one IV ring and discusses monitoring even/odd rings by selecting paired events, but this file's IV event names do not expose `_EVEN` or `_ODD` suffixes in this visible range.
- `UNC_M2P_VERT_RING_TGC_IN_USE.*` uses event code `0xb5` with the same four direction/parity umasks as AD/AKC/AK/BL.

## Control Flow

There is no runtime control flow in the JSON file itself. The implied build and runtime flow is:

1. The perf build includes `tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json` as part of the x86 PMU event database.
2. `tools/perf/pmu-events/jevents.py` parses the JSON descriptors and generates `pmu-events.c` tables.
3. perf links the generated PMU event tables into its event lookup support.
4. Commands such as `perf list` and `perf stat -e <EventName>` can expose or select these Ice Lake Xeon M2PCIe uncore events when the CPU model and PMU unit mapping match.

For the hardware measurement semantics described here, each event counts cycles where the named vertical ring is in use at a ring stop. Passing packets and sunk packets count; packets sent from the ring stop do not count. Direction semantics are topology-sensitive: on one side of the ring `UP` maps to the clockwise ring and `DN` to the counter-clockwise ring, while the other side reverses this mapping.

## State And Data Effects

- This chunk has no mutable program state and performs no reads or writes.
- The generated perf metadata state includes event names, raw event codes, umasks, eligible counters, unit names, package scoping, and descriptions.
- At runtime, consumers configure uncore M2PCIe PMU counters using `EventCode` plus `UMask`; the counters then accumulate hardware cycles for selected vertical ring occupancy conditions.
- `PerPkg: "1"` indicates package-scoped measurement metadata, so consumers should treat the event as package-level uncore state rather than per-core state.
- The event groups encode a stable mapping where `UP_EVEN` is `0x1`, `UP_ODD` is `0x2`, `DN_EVEN` is `0x4`, and `DN_ODD` is `0x8` for the four-variant ring families.

## Dependencies

- The file belongs to the Linux perf PMU event database under `tools/perf/pmu-events/arch/x86/icelakex`.
- `tools/perf/pmu-events/jevents.py` and the perf build rules in `tools/perf/pmu-events/Build` are responsible for parsing this JSON and emitting generated C tables.
- `tools/perf/pmu-events/README` documents that JSON files under `pmu-events/arch/<arch>` are converted into `pmu-events.c` and then linked into perf.
- CPU/model selection depends on the surrounding x86 mapfile and the `icelakex` event directory, outside this chunk.
- Runtime interpretation depends on perf's PMU lookup and uncore event encoding logic, plus the kernel-exposed M2PCIe uncore PMU instances.
- The hardware contract behind these descriptors is the Ice Lake Xeon uncore I/O/M2PCIe PMU. The JSON names and codes are not self-validating without the processor uncore event specification.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong `EventCode` or `UMask` would still parse as valid JSON but would program a different hardware event.
- The chunk starts in the middle of a JSON object, so line-range-local tools cannot parse this slice alone as standalone JSON. Whole-file parsers must include preceding lines to see the complete `UNC_M2P_VERT_RING_AD_IN_USE.DN_EVEN` descriptor.
- Event naming, event code, and umask suffixes must stay aligned. For example, `DN_ODD` should remain paired with `UMask 0x8`; swapping suffixes while leaving valid hex values would silently mislabel measurements.
- Similar descriptions contain copy/paste artifacts such as "JKT" in AKC/TGC descriptions, "We really have two rings in --" in AK descriptions, missing spaces after `ring stop.`, and double spaces in some BL descriptions. These are documentation-quality risks, but changing them may alter generated user-visible perf descriptions.
- The IV description references `UP_EVEN`, `DN_EVEN`, `UP_ODD`, and `DN_ODD` selection even though the visible IV descriptors are only `UP` and `DN`; this may be inherited text or may rely on events outside the visible range/specification.
- All events are marked `Experimental`; scripts or users may filter, display, or treat them differently from stable events.
- The final line closes the top-level array. Any added object before this close must preserve comma placement and valid JSON formatting.

## Unresolved Cross-Chunk References

- The full `UNC_M2P_VERT_RING_AD_IN_USE.DN_EVEN` object begins before line 10854; this chunk only shows its `UMask` and `Unit` tail.
- Earlier chunks define preceding M2PCIe events, including the event families that lead into the vertical ring occupancy block.
- The x86 model map that selects the `icelakex` directory is outside this chunk.
- The generated `pmu-events.c` output is not present in this source chunk and is normally produced during the perf build.
- Kernel and perf runtime code that maps `Unit: "M2PCIe"` to actual uncore PMU devices is outside this JSON file.
- The authoritative Intel uncore PMU documentation needed to verify the copy/paste text and IV parity wording is not visible in this chunk.
