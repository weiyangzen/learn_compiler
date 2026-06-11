# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/nose.py

Source group: `group-000059-f2c6cbcf4de4`
Grouped report: `Docs/researches/groups/group-000059-f2c6cbcf4de4_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/nose.py`
- Purpose: compatibility plugin for nose-style `setup`/`teardown` on plain pytest `Function` items.
- Key symbols/config: hook `pytest_runtest_setup`, helper `call_optional`, exclusions for `TestCaseFunction`, and deprecation text via `NOSE_SUPPORT`.
- Dependencies/integration: uses `hookimpl(trylast=True)`, `getfixturemarker` to avoid double-running fixture-decorated methods, `Item.addfinalizer` for teardown registration, and depends on Python collection producing `_pytest.python.Function` items.
- Risks/study notes: only function-level behavior lives here; module/class nose bridges are handled elsewhere; any exception from `setup`/`teardown` is allowed to propagate; every successful nose-style call emits a deprecation warning.
