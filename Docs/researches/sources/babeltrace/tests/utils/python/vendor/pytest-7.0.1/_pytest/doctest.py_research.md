# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/doctest.py

Source group: `group-000048-bd8dcb2637c8`
Grouped report: `Docs/researches/groups/group-000048-bd8dcb2637c8_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/doctest.py`
Purpose: doctest collection/execution plugin for Python modules and text files, with pytest-specific output checking, fixture injection, and reporting.

- Important symbols: `pytest_addoption()` registers doctest CLI/ini knobs; `pytest_collect_file()` turns matching `.py`, `.txt`, `.rst` into `DoctestModule` or `DoctestTextfile`; `DoctestItem` runs one doctest and formats failures; `_get_runner()` lazily creates a `PytestDoctestRunner`; `_get_checker()` lazily creates `LiteralsOutputChecker` supporting `ALLOW_UNICODE`, `ALLOW_BYTES`, `NUMBER`.
- Configuration: ini `doctest_optionflags`, `doctest_encoding`; flags `--doctest-modules`, `--doctest-report`, `--doctest-glob`, `--doctest-ignore-import-errors`, `--doctest-continue-on-failure`.
- Dependencies/integration: uses pytest fixtures via `_setup_fixtures()` and `doctest_namespace`; imports modules with `_pytest.pathlib.import_path`; coordinates with capture manager on Darwin; reuses terminal/report abstractions for doctest diffs.
- Risks: monkeypatches `inspect.unwrap` inside `_patch_unwrap_mock_aware()`; Darwin capture workaround flushes current captured output to real stdio; numeric-comparison logic rewrites matched substrings and depends on regex alignment of wanted vs got numbers.
- Study notes: `conftest.py` doctests are imported via pluginmanager’s `_importconftest()` path, not generic module import, so conftest import semantics stay consistent.
