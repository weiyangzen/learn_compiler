# Research: sources/babeltrace/src/cpp-common/bt2c/text-loc-str.hpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/text-loc-str.hpp`
- Purpose: declares text-location formatting options and formatter API.
- Important symbols: `TextLocStrFmt` and `textLocStr(...)`.
- Dependencies/integration: complements `TextLoc`; feeds logging and user-facing diagnostics.
- Risks/study notes: enum is small and closed; any additional format requires both enum and formatter updates.
