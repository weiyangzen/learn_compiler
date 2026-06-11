# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/config/findpaths.py

Source group: `group-000048-bd8dcb2637c8`
Grouped report: `Docs/researches/groups/group-000048-bd8dcb2637c8_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/config/findpaths.py`
Purpose: rootdir/config-file discovery and ini/toml/cfg parsing.

- Important symbols: `load_config_dict_from_file()` supports `.ini`, `.cfg`, `.toml`; `locate_config()` walks ancestors searching `pytest.ini`, `pyproject.toml`, `tox.ini`, `setup.cfg`; `determine_setup()` derives `rootdir`, `inipath`, and config dict from args/inifile/rootdir override.
- Configuration rules: `[pytest]` in `.ini`, `[tool:pytest]` in `.cfg`, `[tool.pytest.ini_options]` in TOML; empty `pytest.ini` still counts as authoritative config; `setup.cfg` with `[pytest]` hard-fails via `CFG_PYTEST_SECTION`.
- Dependencies/integration: uses `iniconfig`, `tomli`, `_pytest.pathlib.absolutepath/commonpath`, and `_pytest.outcomes.fail`; called from `Config._initini()`.
- Risks: path existence checks must tolerate OS-level invalid paths; TOML scalar values are stringified for legacy config compatibility, which can blur original types.
- Study notes: `determine_setup()` falls back through config files, `setup.py`, then common ancestors/cwd; explicit `--rootdir` overrides all auto-detection but must point to an existing directory.
