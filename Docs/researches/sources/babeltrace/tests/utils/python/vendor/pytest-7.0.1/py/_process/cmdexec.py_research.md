# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_process/cmdexec.py

Source group: `group-000053-75170ac6bbb1`
Grouped report: `Docs/researches/groups/group-000053-75170ac6bbb1_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_process/cmdexec.py`
Purpose: convenience wrapper for shell command execution returning decoded stdout or raising a structured error.

Important symbols/configuration: `cmdexec(cmd)` and `ExecutionFailed`, exported as `cmdexec.Error`. Uses `shell=True`, captures both stdout and stderr, and decodes on Python 2 manually.

Dependencies/integration: used by SVN path backends and Windows process-kill fallback; extends `py.error.Error` for ecosystem-consistent exception handling.

Risks/study notes: always invokes a shell, so quoting/escaping burden is pushed to callers; non-zero exit codes raise even if stdout contains useful data; stderr is preserved on the exception object.
