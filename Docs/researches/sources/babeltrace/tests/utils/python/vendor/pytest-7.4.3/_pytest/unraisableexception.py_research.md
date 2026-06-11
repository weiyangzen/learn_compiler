# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/unraisableexception.py

Source group: `group-000060-30952c636f68`
Grouped report: `Docs/researches/groups/group-000060-30952c636f68_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/unraisableexception.py`
- Purpose: captures `sys.unraisablehook` events and converts them into pytest warnings.
- Important symbols: `catch_unraisable_exception`, `unraisable_exception_runtest_hook()`, setup/call/teardown hookwrappers.
- Dependencies: global `sys.unraisablehook`, `traceback.format_exception`, `warnings.warn`, `pytest.PytestUnraisableExceptionWarning`.
- Integration role: makes destructor/finalizer-time failures visible in test results instead of silently ignored interpreter output.
- Risks: global hook replacement has the same process-wide interference concerns as thread exception handling.
- Study notes: warning message includes `err_msg` when available, otherwise defaults to `"Exception ignored in"` plus object repr.
