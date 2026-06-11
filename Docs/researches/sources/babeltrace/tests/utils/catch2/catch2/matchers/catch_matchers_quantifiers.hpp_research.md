# Research: sources/babeltrace/tests/utils/catch2/catch2/matchers/catch_matchers_quantifiers.hpp

Source group: `group-000045-fc90a0a45e98`
Grouped report: `Docs/researches/groups/group-000045-fc90a0a45e98_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/matchers/catch_matchers_quantifiers.hpp`
Purpose: generic “all/none/any” range matchers over either nested matchers or element truthiness. Important symbols: `AllMatchMatcher`, `NoneMatchMatcher`, `AnyMatchMatcher`, `AllTrueMatcher`, `NoneTrueMatcher`, `AnyTrueMatcher`. Dependencies: templated matcher base, move helpers. Integration: higher-order collection assertions. Risks/study notes: all implementations are linear scans; no short summary beyond first failure/success.
