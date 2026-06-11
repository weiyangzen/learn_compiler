# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/compat.py

Source group: `group-000057-7e81079a0fa6`
Grouped report: `Docs/researches/groups/group-000057-7e81079a0fa6_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/compat.py`
Central compatibility layer for Python-version/runtime differences and reflection helpers. Notable symbols are `LEGACY_PATH`/`legacy_path`, `NOTSET`, `importlib_metadata` aliasing, introspection helpers (`getfuncargnames`, `get_default_arg_names`, `get_real_func`, `get_real_method`), text escaping (`ascii_escaped`), `safe_getattr`, `cached_property` fallback, `get_user_id`, and `assert_never`. It depends on `inspect`, `functools`, `py.path`, typing backports, and platform/version checks; integration spans fixture argument discovery, deprecation bridging, path compatibility, and safe reflection across the codebase. Risks are wrapper-unwrapping limits, reliance on function signatures for fixture injection, and legacy `py.path` support that is explicitly transitional. Study notes: `getfuncargnames` and `get_real_func` are high-impact for fixture collection/debugging.
