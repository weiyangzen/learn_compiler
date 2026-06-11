# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/ctf-2-metadata-stream-parser.hpp

Source group: `group-000029-d9c461c905d9`
Grouped report: `Docs/researches/groups/group-000029-d9c461c905d9_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/ctf-2-metadata-stream-parser.hpp`
- Purpose: Declares the stateful CTF 2 metadata-stream parser and its private parsing/validation helpers.
- Important symbols: constructor, static `parse()`, `_parseSection()`, `_parseFragments()`, `_parseFragment()`, `_handle*Fragment()` family, scope-conversion helpers, `_loc()` for stream-relative `TextLoc`, and state such as `_mCurOffsetInStream`, `_mCurFragmentIndex`, `_mClkClasses`, and `_mFcBuilder`.
- Dependencies: Depends on Babeltrace component types, `ctf-ir.hpp`, the metadata-parser base class, the field-class builder, and JSON fragment validators.
- Integration role: Defines the parser’s long-lived state model: current stream offset for error reporting, accumulated clock-class table, persisted field-class aliases, and the evolving trace class.
- Risks: The header declares `_validateTraceClsFragmentRoles()` and `_traceClsScopeFcOfJsonVal()`, but no visible definitions/use sites appear in the provided `.cpp`, which suggests stale declarations or omitted implementation elsewhere. A few comments are inconsistent with the implementation, notably the `_scopeFcOfJsonVal()` key-presence description.
- Study notes: `_loc()` computes byte offsets relative to the whole metadata stream, not just the current fragment, which explains the parser’s careful offset bookkeeping.
