# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/nose.py

Source group: `group-000049-b4c85e9cce88`
Grouped report: `Docs/researches/groups/group-000049-b4c85e9cce88_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/nose.py`
- Purpose: thin compatibility plugin for nose-style `setup`/`teardown` methods on pytest `Function` items.
- Important symbols/config: `pytest_runtest_setup` checks `Function` but excludes `TestCaseFunction`; `call_optional` invokes a named method only if it exists, is callable, and is not marked as a fixture.
- Dependencies/integration/risk: depends on `_pytest.python.Function`, `_pytest.unittest.TestCaseFunction`, and `getfixturemarker`. Risk surface is small but behavioral: only function-level nose hooks are handled here, exceptions from those hooks propagate normally, and module/class support is intentionally delegated elsewhere.
