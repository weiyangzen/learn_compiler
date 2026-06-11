# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/exceptiongroup/_formatting.py

Source group: `group-000060-30952c636f68`
Grouped report: `Docs/researches/groups/group-000060-30952c636f68_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/exceptiongroup/_formatting.py`
- Purpose: backported formatting/printing support for exception groups, including traceback monkeypatching.
- Important symbols: `PatchedTracebackException`, `exceptiongroup_excepthook`, singledispatch helpers `format_exception_only`, `format_exception`, `print_exception`, `print_exc`; suggestion helpers for `NameError`/`AttributeError`.
- Dependencies: stdlib `traceback`, `sys`, `textwrap`, `singledispatch`; internal `BaseExceptionGroup`.
- Integration role: ensures grouped exceptions render with nested traceback structure on old Pythons and some patched Ubuntu environments.
- Risks: import-time monkeypatches of `traceback.TracebackException` and `sys.excepthook` are invasive and global. Formatting limits (`max_group_width`, `max_group_depth`) truncate output.
- Study notes: also patches Ubuntu `apport_python_hook` path if detected; includes a Python implementation of CPython suggestion/Levenshtein logic.
