# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/pluggy/_tracing.py

Source group: `group-000052-1884c4d185b7`
Grouped report: `Docs/researches/groups/group-000052-1884c4d185b7_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/pluggy/_tracing.py`
- Purpose/integration: lightweight structured tracer used by `PluginManager.enable_tracing()`.
- Key points: `TagTracer` stores tag-specific processors/writer callbacks and formats indented messages; `TagTracerSub` builds hierarchical tag scopes. Study note: tracing is opt-in and purely observational, but message formatting includes dictionary extras specially.
