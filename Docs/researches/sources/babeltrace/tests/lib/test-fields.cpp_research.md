# Research: sources/babeltrace/tests/lib/test-fields.cpp

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/lib/test-fields.cpp`
- Purpose/key symbols: Minimal regression tests for `bt2::StringField::clear()`, using `StringFieldRunIn` plus `StringFieldFixture` to materialize a real payload string field in a graph execution context.
- Dependencies/integration: Relies on `utils/run-in.hpp` to create a source component, trace class, event class, event message, and payload field before calling the lambda under test.
- Risks/study notes: Focus is narrow: only value reset and length reset after `clear()`. Good example of how field APIs are only valid once bound to instantiated trace IR objects.
