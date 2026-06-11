# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/config/__init__.py

Source group: `group-000048-bd8dcb2637c8`
Grouped report: `Docs/researches/groups/group-000048-bd8dcb2637c8_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/config/__init__.py`
Purpose: central configuration and plugin-management layer. It builds `Config`, bootstraps builtin/default plugins, parses CLI/config files, loads `conftest.py`, and runs the top-level command flow.

- Important symbols: `main()` and `console_main()` are entrypoints; `ExitCode` enumerates canonical process exit statuses; `PytestPluginManager` extends `pluggy.PluginManager` with plugin arg handling, env loading, setuptools entrypoints, and conftest import logic; `Config` stores parsed options, ini values, cleanup callbacks, and hook proxies.
- Configuration flow: `_prepareconfig()` normalizes args and plugins; `Config._preparse()` merges `PYTEST_ADDOPTS`, ini `addopts`, assertion-rewrite setup, plugin autoload, env plugins, and initial conftest loading; `_initini()` determines `rootpath`, `inipath`, and ini schema defaults.
- Dependencies/integration: ties together `pluggy`, `_pytest.hookspec`, `_pytest.pathlib`, `_pytest.compat.importlib_metadata`, warning handling, assertion rewriting, and terminal reporting. Uses `PathAwareHookProxy` from `.compat`.
- Risks: startup order is delicate; late-loading conftests/options are reconciled via historic hooks; plugin blocking/unblocking via `-p` manipulates pluggy internals (`_name2plugin`); assertion rewrite discovery scans installed distributions.
- Study notes: `Config.getini()` caches coerced values by declared type; conftest loading is directory-ancestor based and caches per directory to reduce filesystem churn.
