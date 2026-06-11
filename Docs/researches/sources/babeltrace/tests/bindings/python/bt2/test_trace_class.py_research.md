# Research: sources/babeltrace/tests/bindings/python/bt2/test_trace_class.py

Source group: `group-000039-328eebae62e9`
Grouped report: `Docs/researches/groups/group-000039-328eebae62e9_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/test_trace_class.py`
- Purpose and role: trace-class creation and container/listener tests using `utils.run_in_component_init()`, covering user attributes, automatic stream-class IDs, explicit-ID mode, mapping/iteration over stream classes, const access, and destruction listeners.
- Risks and study notes: `_assert_raises_in_component_init()` only captures exception types, so the emphasis is “which kind of failure occurs during component init”; listener removal tests also fix handle/object identity rules.
