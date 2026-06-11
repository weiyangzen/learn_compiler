# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_process/killproc.py

Source group: `group-000053-75170ac6bbb1`
Grouped report: `Docs/researches/groups/group-000053-75170ac6bbb1_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_process/killproc.py`
Purpose: cross-platform process termination helper.

Important symbols/configuration: platform-specific `dokill` and public `kill(pid)`. Windows uses either `ctypes` `TerminateProcess` or `taskkill`; POSIX uses `os.kill(pid, 15)`.

Dependencies/integration: small utility under `py.process`.

Risks/study notes: sends SIGTERM on non-Windows, not SIGKILL; Windows fallback shells out; no wait/retry/verification logic.
