# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/runner.py

Source group: `group-000060-30952c636f68`
Grouped report: `Docs/researches/groups/group-000060-30952c636f68_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/runner.py`
- Purpose: core runtest/collect protocol implementation, phase timing, setup stack, and duration reporting.
- Important symbols: hooks `pytest_runtest_protocol`, `pytest_runtest_setup/call/teardown`, `call_and_report()`, `call_runtest_hook()`, `CallInfo`, `SetupState`, `pytest_make_collect_report()`.
- Dependencies: `TestReport`/`CollectReport`, `_pytest.timing`, `_pytest.outcomes` (`Exit`, `Skipped`, `TEST_OUTCOME`), nodes (`Item`, `Collector`, `Node`), and `BaseExceptionGroup` fallback for Python <3.11.
- Integration role: orchestrates setup/call/teardown hooks, converts hook execution into `CallInfo`, and creates reports consumed by terminal and other plugins.
- Risks: `PYTEST_CURRENT_TEST` is process-global environment state; teardown aggregates finalizer exceptions and can raise grouped errors, which changes failure shape on newer Python/backport paths.
- Study notes: `SetupState.stack` preserves insertion order and doubles as active collector chain; `CallInfo.from_call()` uses `time()` for wall-clock timestamps and `perf_counter()` for duration precision.
