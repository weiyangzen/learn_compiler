# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/cacheprovider.py

Source group: `group-000047-42aa2ec539a4`
Grouped report: `Docs/researches/groups/group-000047-42aa2ec539a4_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/cacheprovider.py`
- Purpose: pytest cache plugin implementation, covering persisted key/value cache, last-failed/new-first scheduling, cache inspection, and the `cache` fixture.
- Important symbols: `Cache`, `LFPluginCollWrapper`, `LFPluginCollSkipfiles`, `LFPlugin`, `NFPlugin`, `pytest_addoption`, `pytest_cmdline_main`, `pytest_configure`, `cache` fixture, `pytest_report_header`, `cacheshow`.
- Dependencies/integration: uses JSON, filesystem paths, attr, pytest hooks/fixtures/reports, vendored `TerminalWriter`, and path utilities; integrates as a configured plugin that writes `.pytest_cache` metadata and reorders/deselects items based on prior runs.
- Risks/study notes: cache values must be JSON-serializable; corrupt/unreadable values are silently treated as misses; `lastfailed` path extraction is based on `nodeid.split("::")[0]`; file ordering for `--nf` depends on `st_mtime`, which can be coarse or unstable across filesystems.
