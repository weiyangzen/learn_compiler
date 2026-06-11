# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/timing.py

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/timing.py`
Purpose: stable indirection layer for time functions so tests that monkeypatch `time` do not corrupt pytest’s own runtime measurements.

Important symbols/config: re-exports `perf_counter`, `sleep`, and `time` from the stdlib and defines `__all__` accordingly. No configuration or hook logic.

Dependencies/integration: imported by terminal/session code for elapsed-time and throttled progress updates. It isolates internal callers from external monkeypatching of the `time` module name.

Risks/study notes: deliberately tiny, but correctness depends on other modules importing from `_pytest.timing` instead of `time` directly.
