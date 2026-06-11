# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/legacypath.py

Source group: `group-000058-055c27ac9814`
Grouped report: `Docs/researches/groups/group-000058-055c27ac9814_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/legacypath.py`
- Purpose: backward-compatibility layer reintroducing legacy `py.path.local`-style APIs on top of newer `pathlib`-based pytest internals.
- Important symbols/config:
  - `Testdir` wraps `Pytester` and converts path-returning methods to `LEGACY_PATH`.
  - `TempdirFactory` wraps `TempPathFactory`; `LegacyTmpdirPlugin` exposes `tmpdir_factory` and `tmpdir` fixtures.
  - Monkeypatched compatibility properties/functions include `FixtureRequest.fspath`, `Node.fspath`, `TerminalReporter.startdir`, `Config.rootdir`, `Config.inifile`, and others.
- Dependencies/integration:
  - `pytest_load_initial_conftests()` monkeypatches core classes very early using `MonkeyPatch`.
  - `pytest_configure()` conditionally registers legacy tmpdir compatibility if the `tmpdir` plugin is active.
  - `pytest_plugin_registered()` ensures `LegacyTestdirPlugin` is added when `pytester` appears.
- Notable implementation details:
  - `Config__getini_unknown_type()` revives legacy `pathlist` ini parsing semantics.
  - `Node_fspath_set()` keeps old setter behavior by writing back to `Node.path`.
  - Wrapper fixtures and classes are deliberately thin, forwarding to modern implementations.
- Risks:
  - Extensive monkeypatching of core classes means compatibility behavior depends on patch order and plugin loading order.
  - Legacy path conversions may hide differences in stricter `pathlib` semantics.
- Study notes: this file is compatibility scaffolding, not core behavior; inspect hook timing (`pytest_load_initial_conftests`) first.
