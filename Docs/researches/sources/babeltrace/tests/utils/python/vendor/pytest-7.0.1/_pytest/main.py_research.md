# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/main.py

Source group: `group-000049-b4c85e9cce88`
Grouped report: `Docs/researches/groups/group-000049-b4c85e9cce88_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/main.py`
- Purpose: core command-line/session orchestration, default collection flow, and main runtest loop.
- Important symbols/config: `pytest_addoption` defines many top-level options (`--maxfail`, `--strict-*`, `--collectonly`, `--ignore*`, `--deselect`, `--import-mode`, `--basetemp`, etc.); `wrap_session`, `_main`, `pytest_collection`, `pytest_runtestloop`, `validate_basetemp`, `resolve_collection_argument`, and `Session` are the execution spine.
- Dependencies/integration/risk: depends on `Config`, `PytestPluginManager`, `nodes`, `collect_one_node`, `SetupState`, `FixtureManager`, and `_pytest.pathlib` helpers. Study `Session.collect/perform_collect/genitems/gethookproxy` for collection semantics; key risks are error-heavy control flow, conftest subset hook dispatch, duplicate path suppression, and import/path resolution behavior changing with `--pyargs`/`--import-mode`.
