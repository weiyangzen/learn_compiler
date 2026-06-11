# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_config.py

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_config.py`
Purpose: global switch controlling whether attrs validators execute.

Important symbols/config: module-global `_run_validators`, with `set_run_validators(run)` and `get_run_validators()`.

Dependencies/integration: referenced by generated `__init__` code, `validate()`, and `setters.validate`. The module is a shared mutable runtime flag across the vendored attrs package.

Risks/study notes: this is process-global state, so disabling validators affects all attrs classes in-process. The docstrings mark it deprecated in favor of validator APIs under the newer namespace.
