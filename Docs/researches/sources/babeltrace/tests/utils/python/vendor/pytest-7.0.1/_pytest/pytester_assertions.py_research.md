# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/pytester_assertions.py

Source group: `group-000050-5782a3e8f87c`
Grouped report: `Docs/researches/groups/group-000050-5782a3e8f87c_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/pytester_assertions.py`
- Purpose: assertion helpers split out so they can benefit from pytest assertion rewriting, which `pytester.py` itself cannot because it is imported by `pytest`.
- Important symbols: `assertoutcome` compares counted passed/skipped/failed reports from `HookRecorder.listoutcomes`; `assert_outcomes` validates parsed terminal-summary noun counts including optional `warnings` and `deselected`.
- Dependencies/configuration: depends only on `_pytest.reports.CollectReport` and `TestReport` typing and is imported lazily from `pytester.py`.
- Integration role: provides the concrete equality assertions used by `HookRecorder.assertoutcome` and `RunResult.assert_outcomes`.
- Risks: strict dict equality means any caller-side mismatch in expected keys or parse logic fails hard; functionality is intentionally narrow and assumes upstream count extraction already normalized names such as `errors`/`warnings`.
- Study notes: useful mainly as the assertion-rewriting companion to `pytester`, not as an independent plugin surface.
