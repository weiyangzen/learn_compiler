# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/recwarn.py

Source group: `group-000050-5782a3e8f87c`
Grouped report: `Docs/researches/groups/group-000050-5782a3e8f87c_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/recwarn.py`
- Purpose: warning-capture fixtures and helpers for asserting that code emits warnings, especially deprecations.
- Important symbols: fixture `recwarn`; helper frontends `deprecated_call` and `warns`; reusable `WarningsRecorder` built on `warnings.catch_warnings(record=True)`; `WarningsChecker` adds post-context validation for category and regex matching.
- Dependencies/configuration: uses `check_ispytest`, deprecation constant `WARNS_NONE_ARG`, `fail`, standard `warnings`, and regex compilation.
- Integration role: public testing API for warning assertions and an internal fixture exposed to test functions.
- Risks: category validation happens only if no exception escaped the `with` block; `WarningsChecker.__exit__` scans recorded warnings after the fact, so mixed warning streams can make matching subtle; `expected_warning=None` is deprecated via a warning, not an immediate error.
- Study notes: distinguish pure recording (`WarningsRecorder`) from asserting (`WarningsChecker`); `deprecated_call` is just a specialization of `warns` for deprecation categories.
