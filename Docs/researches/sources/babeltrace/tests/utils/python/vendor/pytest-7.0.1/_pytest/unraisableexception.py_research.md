# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/unraisableexception.py

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/unraisableexception.py`
Purpose: captures “unraisable” exceptions reported through `sys.unraisablehook` during test phases and surfaces them as pytest warnings.

Important symbols/config: `catch_unraisable_exception` temporarily replaces `sys.unraisablehook`; `unraisable_exception_runtest_hook` formats object/error context and emits `pytest.PytestUnraisableExceptionWarning`. All three runtest phases are wrapped with `tryfirst=True`.

Dependencies/integration: depends on Python’s `sys.unraisablehook`, traceback formatting, and the pytest warning category hierarchy. Reporting flows through `_pytest.warnings` and terminal warning summaries.

Risks/study notes: like the thread hook wrapper, this mutates a process-global hook and only stores one captured event. Object reprs in the message can themselves be noisy or side-effectful, though the code just uses `!r` on the captured object.
