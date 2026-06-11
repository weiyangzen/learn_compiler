# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/setuponly.py

Source group: `group-000050-5782a3e8f87c`
Grouped report: `Docs/researches/groups/group-000050-5782a3e8f87c_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/setuponly.py`
- Purpose: implements `--setuponly`/`--setupshow` debug output so users can inspect fixture setup/teardown without running test bodies.
- Important symbols/configuration: CLI flags `--setuponly` and `--setupshow`; hookwrapper `pytest_fixture_setup` records parametrized fixture display state and prints `SETUP`; `pytest_fixture_post_finalizer` prints `TEARDOWN`; `_show_fixture_action` formats scope, dependencies, and cached param values; `pytest_cmdline_main` makes `--setuponly` imply `--setupshow`.
- Dependencies/configuration: coupled to fixture internals (`FixtureDef.cached_result`, `.ids`, `.argnames`, `SubRequest.param`) plus terminal/capture manager access and `Scope` ordering.
- Integration role: debugging/reporting plugin layered on fixture execution, not a collector or runner replacement.
- Risks: relies on nontrivial fixture internals like dynamically attached `cached_param`; suspends and resumes global capture around output, so capture-manager edge cases matter; output indentation depends on current `Scope` enum order.
- Study notes: contrast with `setupplan.py`: this file still performs real fixture setup/teardown, it only suppresses test execution.
