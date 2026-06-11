# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/config/compat.py

Source group: `group-000057-7e81079a0fa6`
Grouped report: `Docs/researches/groups/group-000057-7e81079a0fa6_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/config/compat.py`
Bridges hook-call compatibility between newer `pathlib.Path` arguments and legacy `py.path.local` hook parameters. `imply_paths_hooks` declares the affected hooks, and `PathAwareHookProxy` wraps hook callers so either form can be supplied while emitting `HOOK_LEGACY_PATH_ARG` warnings and validating dual values via `_check_path`. Dependencies are the shared compat/deprecation modules and `_pytest.nodes`. Integration role is to shield plugins and internal callers during the migration away from legacy path APIs. Main risk is semantic drift if both path forms disagree or if plugins assume only one representation.
