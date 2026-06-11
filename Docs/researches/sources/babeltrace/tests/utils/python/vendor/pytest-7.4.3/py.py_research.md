# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/py.py

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/py.py`
- Purpose: tiny compatibility shim for projects importing legacy `py.error`/`py.path` after `pylib` removal.
- Important symbols/deps: imports `_pytest._py.error` and `_pytest._py.path`, then injects them into `sys.modules` under `py.error` and `py.path`.
- Integration/risk/study: only works because Python import resolution will prefer a real `py/__init__.py` when installed; mutating `sys.modules` is deliberate but brittle if import order changes.
