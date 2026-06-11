# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/cacheprovider.py

Source group: `group-000057-7e81079a0fa6`
Grouped report: `Docs/researches/groups/group-000057-7e81079a0fa6_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/cacheprovider.py`
Implements pytest’s persistent cache plugin plus last-failed/new-first scheduling features. `Cache` owns on-disk JSON values and directories under `.pytest_cache` (`v/` and `d/`), while `LFPlugin`, `LFPluginCollWrapper`, `LFPluginCollSkipfiles`, and `NFPlugin` consume cache state to reorder, filter, and persist test selection metadata such as `cache/lastfailed` and `cache/nodeids`; CLI hooks are added in `pytest_addoption`, `pytest_configure`, and `pytest_cmdline_main`. Dependencies include config/hooks, path utilities, reports, fixtures, and terminal output. Integration role is core session behavior: persistent state across runs, `cache` fixture exposure, and collection/runtest hook participation. Risks are stale cache data, JSON read/write failures, path existence assumptions in new-first sorting, and collection filtering that can surprise users when subsets are run.
