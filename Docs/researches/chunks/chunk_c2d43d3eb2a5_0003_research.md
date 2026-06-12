# Chunk Research: chunk_c2d43d3eb2a5_0003

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json`
Line range: 12895-12923

## Scope

This chunk is the final slice of the SkylakeX `uncore-cache.json` PMU event table. It contains the tail of one JSON event object, two complete JSON event objects, and the closing `]` for the top-level array.

All visible event records are deprecated aliases in the `UNC_H_XSNP_RESP.*` namespace for CHA XSNP response events:

- `UNC_H_XSNP_RESP.EXT_RSPS_FWDFE`, visible only from `EventName` through `Unit` in this line range.
- `UNC_H_XSNP_RESP.EXT_RSPS_FWDM`, fully visible.
- `UNC_H_XSNP_RESP.EXT_RSP_HITFSE`, fully visible and immediately followed by the array terminator.

## APIs And Data Defined

The chunk contributes declarative perf PMU event metadata, not C APIs. Each object supplies fields consumed by perf's PMU event tooling and runtime lookup path:

- `EventName` is the user-facing event selector name accepted through perf event aliases.
- `EventCode` and `UMask` encode the raw event selector bits for the PMU event.
- `Counter` limits these events to CHA counters `0,1,2,3`.
- `Unit` is `CHA`, so these aliases belong to the uncore Caching/Home Agent PMU unit.
- `PerPkg` is `1`, indicating package-level event aggregation semantics in this metadata.
- `Experimental` is `1`, marking the events as experimental in the event table.
- `Deprecated` is `1` on the two complete records in this range, and the first partial record visibly belongs to the same deprecated alias sequence.
- `BriefDescription` on the two complete records points users to the replacement names `UNC_CHA_XSNP_RESP.EXT_RSPS_FWDM` and `UNC_CHA_XSNP_RESP.EXT_RSP_HITFSE`.

The visible encodings are:

- `UNC_H_XSNP_RESP.EXT_RSPS_FWDFE`: `UMask` `0x22`, `Unit` `CHA`; its `EventCode`, `Counter`, and deprecation text are before the requested range.
- `UNC_H_XSNP_RESP.EXT_RSPS_FWDM`: `EventCode` `0x32`, `UMask` `0x28`, `Counter` `0,1,2,3`.
- `UNC_H_XSNP_RESP.EXT_RSP_HITFSE`: `EventCode` `0x32`, `UMask` `0x21`, `Counter` `0,1,2,3`.

## Control Flow

There is no executable control flow in this chunk. It is static JSON data.

The only structural flow is JSON parsing order:

1. Finish the already-open `UNC_H_XSNP_RESP.EXT_RSPS_FWDFE` object.
2. Parse the complete `UNC_H_XSNP_RESP.EXT_RSPS_FWDM` object.
3. Parse the complete `UNC_H_XSNP_RESP.EXT_RSP_HITFSE` object.
4. Close the top-level event array at line 12923.

Downstream control flow is outside this file: perf's PMU event generator/parser reads the array, validates field names and encodings, and exposes event aliases for user selection.

## State And Data Effects

This chunk has no direct runtime state effects. It does not mutate memory, configure counters, access hardware, allocate resources, or call code.

The data can indirectly affect perf behavior when this JSON is converted into perf event tables:

- Deprecated aliases may still resolve for compatibility with older event names.
- `EventCode` and `UMask` determine the raw bits programmed for the selected CHA uncore counter.
- `Counter` constrains valid hardware counters for these aliases.
- `PerPkg` influences interpretation/reporting for package-scoped uncore events.
- The closing bracket is structurally significant: malformed edits at this tail can invalidate the entire JSON file.

## Dependencies

- The records depend on the surrounding top-level JSON array that starts earlier in `uncore-cache.json`.
- The first visible event is incomplete within this chunk and depends on earlier lines for its `BriefDescription`, `Counter`, `Deprecated`, and `EventCode` fields.
- The replacement event names referenced by the visible descriptions are defined earlier in the same source file as `UNC_CHA_XSNP_RESP.EXT_RSPS_FWDFE`, `UNC_CHA_XSNP_RESP.EXT_RSPS_FWDM`, and `UNC_CHA_XSNP_RESP.EXT_RSP_HITFSE`.
- The file is part of Linux `tools/perf/pmu-events`, whose build and runtime event lookup machinery consumes architecture-specific JSON event files.
- Semantic correctness depends on Intel SkylakeX uncore PMU documentation for CHA XSNP response event encodings; this JSON chunk only records the metadata.

## Risks And Invariants

- Deprecated aliases must continue to point to the intended replacement events. A mismatch between `BriefDescription` and `EventName` would confuse users and compatibility tooling.
- The alias encodings should remain consistent with their replacement `UNC_CHA_XSNP_RESP.*` events. Divergent `EventCode`, `UMask`, `Counter`, or `Unit` values could make the deprecated alias measure a different hardware condition than the new name.
- Because line 12923 closes the file's top-level JSON array, a trailing comma after the final object or a missing bracket would break parsing of the whole SkylakeX uncore-cache event table.
- The chunk ends the oversized file, so later chunks cannot repair malformed JSON structure introduced here.
- The `UNC_H_` prefix is legacy/deprecated while `Unit` remains `CHA`; consumers should treat these as compatibility aliases rather than current canonical event names.
- `Experimental` and `Deprecated` are string values, matching the style of the surrounding perf PMU JSON data. Converting them to booleans could violate local schema expectations.

## Unresolved Cross-Chunk References

- Lines before 12895 contain the beginning of the `UNC_H_XSNP_RESP.EXT_RSPS_FWDFE` object, including its description, counter list, deprecation marker, and event code.
- Earlier chunks contain the canonical `UNC_CHA_XSNP_RESP.EXT_RSPS_FWDFE`, `UNC_CHA_XSNP_RESP.EXT_RSPS_FWDM`, and `UNC_CHA_XSNP_RESP.EXT_RSP_HITFSE` records referenced by these deprecated aliases.
- The broader `UNC_H_XSNP_RESP.*` deprecated alias group begins before this range; this chunk only captures its final entries.
- Perf's JSON schema handling, event-table generation, and uncore PMU programming paths are outside this chunk.
