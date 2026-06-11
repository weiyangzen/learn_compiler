# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/recwarn.py

Source group: `group-000060-30952c636f68`
Grouped report: `Docs/researches/groups/group-000060-30952c636f68_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/recwarn.py`
- Purpose: warning-capture utilities for tests: fixture `recwarn`, helper `warns()`, and `deprecated_call()`.
- Important symbols: `WarningsRecorder` wraps `warnings.catch_warnings(record=True)` and exposes list-like access; `WarningsChecker` adds post-context assertions for warning class and optional regex match.
- Dependencies: `_pytest.fixtures.fixture`, `_pytest.outcomes.fail`, `_pytest.deprecated.check_ispytest`/`WARNS_NONE_ARG`.
- Integration role: provides pytest’s public warning assertion APIs and a reusable recorder object for plugins/tests.
- Risks: `WarningsChecker` validates types with `issubclass`; invalid tuples or non-warning types raise immediately. Matching compiles regex at exit and only requires one matching expected warning, not all.
- Study notes: `recwarn` sets filter to `"default"` inside the fixture; `WarningsRecorder.__exit__` explicitly resets `_entered` because stdlib `catch_warnings` is not reusable by default.
