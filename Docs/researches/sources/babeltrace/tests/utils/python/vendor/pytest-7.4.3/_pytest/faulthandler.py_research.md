# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/faulthandler.py

Source group: `group-000058-055c27ac9814`
Grouped report: `Docs/researches/groups/group-000058-055c27ac9814_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/faulthandler.py`
- Purpose: always-on faulthandler integration for pytest, plus optional per-test timeout-triggered thread traceback dumps.
- Important symbols/config:
  - `fault_handler_stderr_fd_key` and `fault_handler_originally_enabled_key` store state in `Config.stash`.
  - `pytest_addoption()` adds `faulthandler_timeout` ini.
  - `get_stderr_fileno()` handles normal stderr, invalid fd `-1`, and monkeypatched stderr fallbacks.
- Dependencies/integration:
  - Enables Python stdlib `faulthandler` during `pytest_configure()` and restores prior state in `pytest_unconfigure()`.
  - `pytest_runtest_protocol()` wraps each item with `dump_traceback_later()` / `cancel_dump_traceback_later()`.
  - `pytest_enter_pdb()` and `pytest_exception_interact()` cancel pending dumps before interactive debugging.
- Notable implementation details:
  - Duplicates stderr fd with `os.dup()` so faulthandler writes to a stable descriptor even if stderr objects change.
  - Re-enables faulthandler only if it was already enabled before pytest configured itself.
- Risks:
  - File descriptor lifecycle matters; leaks are prevented only if `pytest_unconfigure()` runs.
  - Fallback to `sys.__stderr__` is explicitly “potentially dangerous” but necessary for xdist/non-file stderr objects.
- Study notes: this file is small but important operational glue; the main behavior is entirely hook-driven and stash-backed.
