# Research: sources/babeltrace/src/cpp-common/bt2c/text-loc.hpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/text-loc.hpp`
- Purpose: immutable value object for source offset, line, and column.
- Important symbols: `TextLoc`, `offset()`, `lineNo()`, `colNo()`, `naturalLineNo()`, `naturalColNo()`.
- Dependencies/integration: foundational for parsers, validators, and logger text-location formatting.
- Risks/study notes: stores zero-based positions internally and exposes one-based “natural” accessors for diagnostics.
