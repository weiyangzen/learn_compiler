# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/runner.py

Source group: `group-000050-5782a3e8f87c`
Grouped report: `Docs/researches/groups/group-000050-5782a3e8f87c_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/runner.py`
- Purpose: default collect/setup/call/teardown protocol, timing capture, interactive-exception handling, and fixture-stack lifecycle for a pytest session.
- Important symbols/configuration: CLI options `--durations` and `--durations-min`; `pytest_runtest_protocol` and `runtestprotocol` orchestrate phases and log hooks; `call_and_report` and `call_runtest_hook` wrap hooks into `CallInfo`; `CallInfo.from_call` records result/exception/timing; `pytest_make_collect_report` builds `CollectReport`; `SetupState` manages collector/item setup stack and finalizers.
- Dependencies/configuration: depends on reports layer, `_pytest.timing`, `ExceptionInfo`, node interfaces, outcome exception types (`Exit`, `Skipped`, `TEST_OUTCOME`), and terminal hooks.
- Integration role: main execution engine between collected `Item`s/`Collector`s and report generation; most test running passes through this file’s hooks and helper classes.
- Risks: `SetupState` assumes stack consistency across items and rethrows only the first teardown exception; `pytest_runtest_call` mutates `sys.last_*` globals for postmortem debugging; environment variable `PYTEST_CURRENT_TEST` is globally updated per phase; interactive exception detection intentionally excludes skip/xfail-style control flow.
- Study notes: study `runtestprotocol` with `SetupState.teardown_exact` to understand fixture/collector teardown boundaries; `CallInfo` is the generic timing/error wrapper used both for collection and execution.
