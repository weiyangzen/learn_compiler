# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/config/findpaths.py

Source group: `group-000057-7e81079a0fa6`
Grouped report: `Docs/researches/groups/group-000057-7e81079a0fa6_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/config/findpaths.py`
Implements config-file discovery and rootdir determination. Important functions are `_parse_ini_config`, `load_config_dict_from_file`, `locate_config`, `get_common_ancestor`, `get_dirs_from_args`, `determine_setup`, and `is_fs_root`; supported config sources are `pytest.ini`, `.pytest.ini`, `pyproject.toml`, `tox.ini`, and `setup.cfg`, with TOML normalized back into string/list-of-string values. Dependencies include `iniconfig`, TOML parsers, path helpers, and `UsageError`/`fail`. Integration role is early bootstrap: `Config._initini` relies on it to establish `rootpath`, `inipath`, and raw config values before plugin/conftest loading. Risks are precedence surprises between candidate config files, nodeid/path argument normalization, and special-case behavior for deprecated `[pytest]` in `setup.cfg`.
