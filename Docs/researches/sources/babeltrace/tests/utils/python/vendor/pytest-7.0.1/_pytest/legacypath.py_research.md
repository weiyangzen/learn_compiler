# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/legacypath.py

Source group: `group-000049-b4c85e9cce88`
Grouped report: `Docs/researches/groups/group-000049-b4c85e9cce88_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/legacypath.py`
- Purpose: backward-compatibility layer for plugins/tests still expecting `py.path`-style objects while pytest internals move to `pathlib.Path`.
- Important symbols/config: `Testdir` wraps `Pytester`; `TempdirFactory` wraps `TempPathFactory`; helper shims expose legacy properties like `FixtureRequest.fspath`, `TerminalReporter.startdir`, `Config.rootdir/inifile/invocation_dir`, `Session.startdir`, `Node.fspath`, and `Cache.makedir`.
- Dependencies/integration/risk: relies heavily on `MonkeyPatch` in `pytest_load_initial_conftests` and `pytest_configure`, and conditionally registers `LegacyTmpdirPlugin`/`LegacyTestdirPlugin`. Main risks are monkeypatching core classes early, preserving deprecated semantics indefinitely, and special cases like `Config__getini_unknown_type("pathlist")` asserting `inipath` exists.
