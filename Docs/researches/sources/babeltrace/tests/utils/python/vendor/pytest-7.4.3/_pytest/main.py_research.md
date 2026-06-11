# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/main.py

Source group: `group-000058-055c27ac9814`
Grouped report: `Docs/researches/groups/group-000058-055c27ac9814_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/main.py`
- Purpose: core test session orchestration: CLI options for collection/execution, session lifecycle, collection traversal, duplicate handling, ignore logic, and main runtest loop.
- Important symbols/config:
  - `pytest_addoption()` defines many central options/ini entries: `norecursedirs`, `testpaths`, `-x/--exitfirst`, `--maxfail`, `--strict-*`, `--continue-on-collection-errors`, `--rootdir`, collection filters, `--import-mode`, `--basetemp`, etc.
  - `wrap_session()` is the top-level error-handling shell around configure/sessionstart/main/sessionfinish/unconfigure.
  - `Session` is the root `FSCollector`.
  - `resolve_collection_argument()` parses `path::node::selection` CLI syntax.
- Dependencies/integration:
  - Uses hooks heavily: `pytest_collection`, `pytest_runtestloop`, `pytest_collectreport`, `pytest_collection_modifyitems`, `pytest_runtest_protocol`.
  - Session owns `_fixturemanager` and `_setupstate`, installed by other plugins during session start.
  - Collection uses `visit()`, hook proxies, and `collect_one_node()`.
- Notable implementation details:
  - `validate_basetemp()` blocks empty/current/ancestor paths, including resolved symlink ancestors.
  - `pytest_ignore_collect()` combines conftest path lists, CLI ignore settings, virtualenv detection, and `norecursedirs`.
  - `Session.collect()` maintains caches for file collectors, package roots, and matched nodes to avoid duplicate collection and duplicate fixture parsing.
  - `Session.gethookproxy()` restricts active conftests per filesystem path through a subset hook caller.
- Risks:
  - Collection behavior is sensitive to hook ordering and conftest visibility.
  - Duplicate path suppression depends on shared pluginmanager state `_duplicatepaths`.
  - `wrap_session()` catches broad `BaseException`; internal error handling path is critical for not losing diagnostics.
- Study notes:
  - Read in order: `wrap_session` -> `_main` -> `Session.perform_collect` -> `Session.collect/genitems`.
  - This file is the execution spine; many other plugins attach through the hooks it invokes.
