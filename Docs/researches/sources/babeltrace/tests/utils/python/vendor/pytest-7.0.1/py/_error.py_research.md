# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_error.py

Source group: `group-000053-75170ac6bbb1`
Grouped report: `Docs/researches/groups/group-000053-75170ac6bbb1_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_error.py`
Purpose: lazily generates errno-specific exception classes and wraps OS calls to normalize failures as `py.error.*`.

Important symbols/configuration: base `Error`, `_winerrnomap`, `ErrorMaker.__getattr__`, `_geterrnoclass`, and `checked_call`. Module instance `error = ErrorMaker('py.error')` is injected into `sys.modules`.

Dependencies/integration: depends on `errno`, `os.strerror`, and runtime `OSError`/`EnvironmentError`. Other path/process modules consistently call `py.error.checked_call(...)` to translate raw OS exceptions.

Risks/study notes: global module replacement is unusual but intentional; Windows mapping is partial and may re-raise unknown `WindowsError`; `checked_call` uses function name/args only in raised message, not original errno payload; Python 2 compatibility shows up via `EnvironmentError`/`WindowsError`.
