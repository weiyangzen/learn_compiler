# Research: sources/babeltrace/tests/utils/catch2/catch2/internal/catch_wildcard_pattern.cpp

Source group: `group-000045-fc90a0a45e98`
Grouped report: `Docs/researches/groups/group-000045-fc90a0a45e98_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/internal/catch_wildcard_pattern.cpp`
Purpose: simple leading/trailing `*` wildcard matcher with optional case folding. Important symbols: `WildcardPattern` ctor, `matches`, `normaliseString`. Dependencies: string helpers, internal error macro. Integration: likely used by test-name/tag pattern matching infrastructure. Risks/study notes: only supports wildcards at start/end, not full glob syntax; trims both pattern and input before matching.
