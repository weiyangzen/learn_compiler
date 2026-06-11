# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/doctest.py

Source group: `group-000058-055c27ac9814`
Grouped report: `Docs/researches/groups/group-000058-055c27ac9814_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/doctest.py`
- Purpose: pytest doctest plugin that collects doctests from `.py` modules and text files, injects fixtures into doctest globals, runs examples through custom runner/checker logic, and formats failures for pytest’s terminal/reporting pipeline.
- Important symbols/config:
  - `pytest_addoption()` registers `doctest_*` ini/options such as `doctest_optionflags`, `doctest_encoding`, `--doctest-modules`, `--doctest-report`, `--doctest-glob`, `--doctest-ignore-import-errors`, and `--doctest-continue-on-failure`.
  - `DoctestModule` and `DoctestTextfile` are collectors; `DoctestItem` is the executable item.
  - Lazy globals `RUNNER_CLASS` and `CHECKER_CLASS` defer `doctest` import cost.
  - `_get_flag_lookup()` adds custom flags `ALLOW_UNICODE`, `ALLOW_BYTES`, and `NUMBER`.
- Dependencies/integration:
  - Hooks into file collection with `pytest_collect_file()`.
  - Uses `_pytest.fixtures.FixtureRequest` plus the `doctest_namespace` session fixture to expose fixtures/globals inside doctests.
  - Imports modules with `_pytest.pathlib.import_path`; imports `conftest.py` via plugin manager special path.
  - Uses `approx` from `_pytest.python_api` for tolerant numeric comparison in doctest output.
- Notable implementation details:
  - `_init_runner_class()` builds `PytestDoctestRunner`, a `doctest.DebugRunner` variant that accumulates failures instead of immediately printing/terminating.
  - `MockAwareDocTestFinder` patches stdlib doctest internals to avoid recursion into mocks, recover property/cached_property line numbers, and work around CPython bugs.
  - `LiteralsOutputChecker` rewrites unicode/bytes literal prefixes and normalizes numeric precision before fallback string comparison.
  - Darwin-specific `_disable_output_capturing_for_darwin()` suspends capture to avoid stdout loss.
- Risks:
  - Heavy dependence on doctest private/stdlib internals (`_find_lineno`, `_find`, `_from_module`) is version-sensitive.
  - `get_optionflags()` assumes every configured flag exists in `_get_flag_lookup`; bad ini values likely raise `KeyError`.
  - Several type ignores document Liskov/signature mismatches and `None` line-number handling.
- Study notes: follow control flow `pytest_collect_file -> DoctestModule/DoctestTextfile.collect -> DoctestItem.setup/runtest/repr_failure`; custom comparison behavior lives entirely in `_init_checker_class()`.
