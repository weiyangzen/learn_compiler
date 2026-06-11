# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/faulthandler.py

Source group: `group-000048-bd8dcb2637c8`
Grouped report: `Docs/researches/groups/group-000048-bd8dcb2637c8_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/faulthandler.py`
Purpose: enables Python `faulthandler` during pytest runs and optionally schedules traceback dumps for long-running tests.

- Important symbols: `pytest_addoption()` adds ini `faulthandler_timeout`; `pytest_configure()` duplicates stderr FD and enables `faulthandler` on that stream; `pytest_runtest_protocol()` schedules `dump_traceback_later()`/cancel around each test; `pytest_enter_pdb()` and `pytest_exception_interact()` cancel pending dumps before interactive debugging.
- Dependencies/integration: stores state in `Config.stash` using typed `StashKey`s; uses pytest hook ordering (`trylast`, `tryfirst`) to wrap runtest cleanly.
- Risks: `get_stderr_fileno()` falls back to `sys.__stderr__` when `sys.stderr` is non-FD-backed or monkeypatched; FD duplication and later restore must stay balanced to avoid leaking descriptors.
- Study notes: re-enables faulthandler on unconfigure only if it was originally enabled before pytest touched it.
