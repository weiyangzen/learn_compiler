# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/skipping.py

Source group: `group-000060-30952c636f68`
Grouped report: `Docs/researches/groups/group-000060-30952c636f68_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/skipping.py`
- Purpose: skip/skipif/xfail marker evaluation and report rewriting.
- Important symbols/configuration: option `--runxfail`, ini `xfail_strict`; dataclasses `Skip` and `Xfail`; functions `evaluate_condition()`, `evaluate_skip_marks()`, `evaluate_xfail_marks()`; stash key `xfailed_key`.
- Dependencies: marks API (`Mark`, `Item.iter_markers`), `fail`, `skip`, `xfail`, `CallInfo`, `BaseReport`, `StashKey`.
- Integration role: runs in setup/call/makereport hooks to decide whether tests are skipped, not run, or have outcomes rewritten to XFAIL/XPASS.
- Risks: string conditions are `eval()`’d against an augmented globals dict, so behavior depends on item globals and hook-provided namespaces. Boolean conditions without `reason=` hard-fail.
- Study notes: `pytest_configure()` monkeypatches `pytest.xfail` into a no-op under `--runxfail`; report rewriting sets `rep.wasxfail`, which later drives terminal status mapping.
