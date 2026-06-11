# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/stepwise.py

Source group: `group-000060-30952c636f68`
Grouped report: `Docs/researches/groups/group-000060-30952c636f68_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/stepwise.py`
- Purpose: stop-on-failure and resume-from-last-failure workflow.
- Important symbols/configuration: options `--sw`/`--stepwise` and `--sw-skip`/`--stepwise-skip`; `STEPWISE_CACHE_DIR`; `StepwisePlugin`.
- Dependencies: `Config.cache`, `Session`, `nodes.Item`, `TestReport`.
- Integration role: registers only when stepwise is enabled, prunes collected items before execution, updates cache at session finish, and sets `session.shouldstop` on failure.
- Risks: persistence is disabled for xdist workers to avoid races; resume logic depends on exact `nodeid` stability, so renamed/parametrized tests invalidate cached positions.
- Study notes: `--stepwise-skip` implicitly enables stepwise and skips stopping on the first failure only once.
