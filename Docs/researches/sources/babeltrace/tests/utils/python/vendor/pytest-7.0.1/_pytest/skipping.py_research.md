# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/skipping.py

Source group: `group-000050-5782a3e8f87c`
Grouped report: `Docs/researches/groups/group-000050-5782a3e8f87c_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/skipping.py`
- Purpose: skip and xfail marker evaluation plus report rewriting for skipped, xfailed, and xpassed outcomes.
- Important symbols/configuration: CLI `--runxfail`; ini `xfail_strict`; `evaluate_condition` handles string `eval` or boolean conditions and enforces reason rules; `evaluate_skip_marks` and `evaluate_xfail_marks` return frozen `Skip`/`Xfail` records; `xfailed_key` stores per-item evaluation in `stash`; runtest hooks enforce skip/xfail behavior and mutate reports in `pytest_runtest_makereport`; `pytest_report_teststatus` maps xfail/xpass to terminal letters.
- Dependencies/configuration: depends on mark structures, `Item.iter_markers`, `CallInfo`, `BaseReport`, `stash.StashKey`, and outcome helpers `skip`, `xfail`, `fail`.
- Integration role: policy layer sitting on top of collection/runner/reporting that decides whether tests run and how their results are reclassified.
- Risks: string conditions are executed with `eval` against a synthesized namespace including plugin-provided dictionaries and test globals; misuse without `reason=` on boolean conditions becomes a hard failure; `--runxfail` monkeypatches `pytest.xfail`, which is intentionally hacky but global.
- Study notes: follow the three runtest hooks in order; note that xfail evaluation can be refreshed during call to support dynamically added marks; report outcome rewriting happens after execution, not before.
