# Research: sources/babeltrace/tests/bindings/python/bt2/test_value.py

Source group: `group-000039-328eebae62e9`
Grouped report: `Docs/researches/groups/group-000039-328eebae62e9_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/test_value.py`
- Purpose and role: exhaustive value-wrapper contract tests for `create_value()`, const-value creation via queries, numeric wrappers (`BoolValue`, signed/unsigned integer, real), and container/string wrappers (`StringValue`, `ArrayValue`, `MapValue`), including operator parity with raw Python values.
- Risks and study notes: `_TestNumeric` defines a large operator matrix that effectively specifies Python-like coercion, comparison, and immutability behavior for const wrappers; copy/deepcopy are intentionally unsupported, and mutation/type-conversion rules here are central to most higher-level tests that pass Python data through `bt2`.
