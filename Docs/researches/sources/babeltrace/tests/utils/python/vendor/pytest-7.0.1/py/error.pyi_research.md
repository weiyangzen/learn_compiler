# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/error.pyi

Source group: `group-000053-75170ac6bbb1`
Grouped report: `Docs/researches/groups/group-000053-75170ac6bbb1_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/error.pyi`
Purpose: type stub exposing the `py.error` errno exception surface.

Important symbols/configuration: `checked_call`, base `Error`, and a long list of errno-specific subclasses like `ENOENT`, `EEXIST`, `EACCES`, etc.

Dependencies/integration: matches the dynamic class-generation behavior from `_error.py` for type checkers.

Risks/study notes: runtime classes are created lazily, while the stub lists them eagerly; static surface may diverge from platform-specific runtime availability.
