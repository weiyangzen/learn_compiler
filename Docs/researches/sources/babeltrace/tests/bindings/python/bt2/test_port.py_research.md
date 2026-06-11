# Research: sources/babeltrace/tests/bindings/python/bt2/test_port.py

Source group: `group-000039-328eebae62e9`
Grouped report: `Docs/researches/groups/group-000039-328eebae62e9_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/test_port.py`
- Purpose and role: exhaustive port-container tests for user components and generic const components, covering add semantics, duplicate-name errors, dict-like lookup/iteration/length, basic properties (`name`, `connection`, `is_connected`), and `user_data` lifetime.
- Risks and study notes: `TestSelfPortUserData` is especially important because it validates retention and eventual release of arbitrary Python `user_data`; those assertions rely on destructor/refcount timing, making this file sensitive to ownership changes in the bindings.
