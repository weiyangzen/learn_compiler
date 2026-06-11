# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/timing.py

Source group: `group-000060-30952c636f68`
Grouped report: `Docs/researches/groups/group-000060-30952c636f68_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/timing.py`
- Purpose: stable indirection layer for time functions used by pytest.
- Important symbols: re-exported `perf_counter`, `sleep`, `time`; `__all__`.
- Dependencies: stdlib `time`.
- Integration role: lets pytest internals avoid user monkeypatching of `time` module symbols affecting runtime measurements.
- Risks: thin wrapper only; callers still depend on real OS clock behavior.
- Study notes: runner and terminal code use this module for both wall-clock timestamps and precise durations.
