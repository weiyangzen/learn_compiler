# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_process/forkedfunc.py

Source group: `group-000053-75170ac6bbb1`
Grouped report: `Docs/researches/groups/group-000053-75170ac6bbb1_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_process/forkedfunc.py`
Purpose: run a Python callable in a forked child process and collect return value plus captured stdout/stderr.

Important symbols/configuration: `ForkedFunc`, `Result`, `get_unbuffered_io`, and constant `EXITSTATUS_EXCEPTION = 3`. Child return values are serialized with `marshal` into temp files.

Dependencies/integration: uses `os.fork`, `py.path.local.mkdtemp`, and `py.code.ExceptionInfo` for crash reporting. Complements the capture/process stack for Unix-style isolation.

Risks/study notes: Unix-only by construction; `marshal` only supports a limited set of return types; child exceptions are collapsed into crash text on stderr plus exit status 3, not re-raised objects; tempdir cleanup depends on parent lifecycle and `__del__`.
