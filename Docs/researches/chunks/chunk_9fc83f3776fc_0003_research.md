# Chunk Research: chunk_9fc83f3776fc_0003

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json`
Line range: 12830-13057

## Scope and Role

This chunk is the final segment of the CascadelakeX uncore cache PMU event table. It is JSON data consumed by Linux perf's PMU event tooling; it contains no functions, classes, executable control flow, or local state mutation.

The requested range begins inside the tail of one deprecated `UNC_H_WRITE_NO_CREDITS.MC1_SMI1` event object and then contains a complete block of deprecated `UNC_H_XSNP_RESP.*` event aliases. The file closes with the top-level JSON array terminator at line 13057.

## Visible APIs and Event Records

- Lines 12830-12836 expose the trailing fields of `UNC_H_WRITE_NO_CREDITS.MC1_SMI1`: `EventCode` `0x5A`, `UMask` `0x2`, `Unit` `CHA`, `Counter` availability inherited from the preceding lines, and `PerPkg`/`Experimental` set to `"1"`. Its `BriefDescription`, `Counter`, and `Deprecated` fields start just before this chunk.
- Lines 12837-13056 define 20 complete deprecated `UNC_H_XSNP_RESP.*` aliases. Every visible `UNC_H_XSNP_RESP` record has `Counter` `"0,1,2,3"`, `Deprecated` `"1"`, `EventCode` `"0x32"`, `Experimental` `"1"`, `PerPkg` `"1"`, and `Unit` `"CHA"`.
- The `BriefDescription` of each complete record points users to the matching renamed `UNC_CHA_XSNP_RESP.*` event, preserving the same suffix while changing the prefix from `UNC_H` to `UNC_CHA`.
- The complete `UNC_H_XSNP_RESP` aliases cover four requester/source groups: `ANY`, `CORE`, `EVICT`, and `EXT`.
- Each requester/source group covers five response forms: `RSPI_FWDFE`, `RSPI_FWDM`, `RSPS_FWDFE`, `RSPS_FWDM`, and `RSP_HITFSE`.
- The visible `UMask` values encode the source group and response subtype. For example, `CORE_*` values are in the `0x40`/`0x50` range, `EVICT_*` in the `0x80`/`0x90` range, `EXT_*` in the `0x20`/`0x30` range, and `ANY_*` in the `0xe0`/`0xf0` range.

## Control Flow

There is no runtime control flow in this chunk. At build or runtime, perf's event-table readers parse the surrounding JSON array and expose each object as a named event descriptor.

The practical dispatch path is data-driven: users or tools request an `EventName`; perf resolves the matching JSON object for the CascadelakeX PMU map, programs the listed `EventCode` and `UMask` on counters `0,1,2,3` for the `CHA` uncore unit, and reports the event at package scope because `PerPkg` is set.

Deprecation flow is also declarative. The old `UNC_H_*` names remain present for compatibility, but the `Deprecated` flag and `BriefDescription` steer consumers toward the corresponding `UNC_CHA_*` names.

## State and Data Model

- The top-level file state is a JSON array of PMU event objects. This chunk terminates that array.
- Event objects are flat key/value maps with string-valued numeric fields, matching the pmu-events JSON schema style used throughout `tools/perf/pmu-events`.
- The visible records model uncore CHA events for CascadelakeX. `Unit: "CHA"` binds these events to the cache/home-agent PMU rather than to core PMUs.
- `Counter: "0,1,2,3"` declares the programmable counter set on which these events may be scheduled.
- `PerPkg: "1"` indicates package-level aggregation semantics for these uncore events.
- `Experimental: "1"` marks these events as experimental in the event metadata, even though the aliases are also deprecated.
- `Deprecated: "1"` is present on all complete `UNC_H_XSNP_RESP` records and on the partial `UNC_H_WRITE_NO_CREDITS.MC1_SMI1` object through its preceding line.

## Dependencies

- The chunk depends on the surrounding JSON array opening and prior event objects for syntactic completeness; the first visible object is incomplete without lines 12826-12829, and the file as a whole depends on the opening `[` at line 1.
- Perf's pmu-events parser and generated event tables depend on exact key names such as `EventName`, `EventCode`, `UMask`, `Unit`, `PerPkg`, `Deprecated`, and `Experimental`.
- Runtime meaning depends on the Linux perf uncore PMU code for Intel CascadelakeX CHA events, which interprets `EventCode`/`UMask` and maps `Unit: "CHA"` to actual PMU devices.
- The deprecated aliases depend on the replacement `UNC_CHA_WRITE_NO_CREDITS.*` and `UNC_CHA_XSNP_RESP.*` events elsewhere in the same file or adjacent chunks for the preferred API surface.
- Hardware interpretation depends on Intel uncore event encoding for CHA cross-snoop responses and write-credit stalls; this JSON stores encodings but does not define hardware semantics.

## Risks and Invariants

- The range starts mid-object. A chunk-only parser would see invalid JSON because lines 12830-12836 omit the object's opening brace and fields before `EventCode`.
- The chunk ends the file. Any merged report should note that no later chunk can complete additional records after line 13057.
- Deprecated aliases are still behaviorally significant. Removing them can break scripts or dashboards that use old `UNC_H_*` event names, even though the metadata recommends `UNC_CHA_*`.
- The visible `BriefDescription` strings are the only in-band mapping from old `UNC_H_XSNP_RESP.*` names to new `UNC_CHA_XSNP_RESP.*` names. Automated migration should preserve suffixes exactly and should not infer broader renames without checking the rest of the file.
- All numeric encodings are stored as strings. Consumers must parse `"0x32"`, `"0xe4"`, and similar values as numeric PMU encodings where needed, not as decimal text.
- Because all complete events share `EventCode` `0x32`, the `UMask` is the distinguishing selector. Incorrect deduplication on event code alone would collapse distinct cross-snoop response events.
- `Experimental` and `Deprecated` are independent flags here. Tooling should not assume an experimental event is current, nor that a deprecated event is non-programmable.

## Unresolved Cross-Chunk References

- Lines immediately before 12830 are needed to fully describe `UNC_H_WRITE_NO_CREDITS.MC1_SMI1`, including its deprecation notice and replacement `UNC_CHA_WRITE_NO_CREDITS.MC1_SMI1`.
- Earlier chunks are needed to locate the preferred `UNC_CHA_XSNP_RESP.*` definitions referenced by every complete record in this range.
- Earlier chunks are needed to determine whether the same `EventCode`/`UMask` pairs are duplicated under non-deprecated names and whether additional `UNC_H_XSNP_RESP` variants precede this final block.
- Perf parser/generator code outside this JSON file is needed to confirm how `Deprecated`, `Experimental`, and `PerPkg` fields are surfaced in `perf list`, generated C tables, and user-facing warnings.
