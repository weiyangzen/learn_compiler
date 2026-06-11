# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/config/compat.py

Source group: `group-000048-bd8dcb2637c8`
Grouped report: `Docs/researches/groups/group-000048-bd8dcb2637c8_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/config/compat.py`
Purpose: hook-call compatibility shim for the transition from `py.path.local` hook arguments to `pathlib.Path`.

- Important symbols: `imply_paths_hooks` maps affected hook names to their new/legacy parameter names; `PathAwareHookProxy.__getattr__()` wraps only those hooks and injects/validates both `pathlib.Path` and `LEGACY_PATH`.
- Dependencies/integration: depends on `..compat.LEGACY_PATH`, `legacy_path()`, deprecation message `HOOK_LEGACY_PATH_ARG`, and `_pytest.nodes._check_path`; `Config` uses this proxy for `self.hook`.
- Risks: dual-argument compatibility means hooks can still be called with conflicting `path` and `fspath`; `_check_path()` is the guard against mismatched values.
- Study notes: wrapper is cached per hook name in `self.__dict__`, so cost is paid once and later calls bypass repeated wrapping.
