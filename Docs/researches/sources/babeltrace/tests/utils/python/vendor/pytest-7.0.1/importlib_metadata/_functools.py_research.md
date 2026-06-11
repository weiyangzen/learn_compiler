# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/importlib_metadata/_functools.py

Source group: `group-000052-1884c4d185b7`
Grouped report: `Docs/researches/groups/group-000052-1884c4d185b7_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/importlib_metadata/_functools.py`
- Purpose/integration: local copies of generic memoization utilities used in fast-path scanning and case-folding.
- Key points: `method_cache` rewrites the bound method on first use so each instance gets its own cache; `pass_none` short-circuits wrapped functions when the first argument is `None`. Study note: `method_cache` changes instance attributes at runtime, which matters when tracing object state.
