# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/stepwise.py

Source group: `group-000050-5782a3e8f87c`
Grouped report: `Docs/researches/groups/group-000050-5782a3e8f87c_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/stepwise.py`
- Purpose: implements stepwise test execution, resuming from the last failing test across runs and optionally skipping the first repeated failure once.
- Important symbols/configuration: CLI flags `--sw/--stepwise` and `--sw-skip/--stepwise-skip`; cache key `STEPWISE_CACHE_DIR`; `pytest_configure` registers `StepwisePlugin`; `pytest_sessionfinish` clears cached failure when plugin is inactive; `StepwisePlugin` tracks `lastfailed`, prunes collected items before the failure point, updates `session.shouldstop` on failure, and persists state at session end.
- Dependencies/configuration: relies on pytest cache provider, `Session`, collection deselection hooks, and `TestReport` outcomes.
- Integration role: stateful session-control plugin layered on top of collection and runtest reporting.
- Risks: behavior depends on stable `nodeid` values across runs; if tests are renamed/reordered, the plugin falls back to not skipping; cache clearing when stepwise is disabled is global for this feature and may surprise users expecting persistence.
- Study notes: the main control points are `pytest_collection_modifyitems` for skipping already-passed items and `pytest_runtest_logreport` for capturing the next resume point.
