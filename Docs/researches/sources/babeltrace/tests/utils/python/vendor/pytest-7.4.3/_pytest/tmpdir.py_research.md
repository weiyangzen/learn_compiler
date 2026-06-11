# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/tmpdir.py

Source group: `group-000060-30952c636f68`
Grouped report: `Docs/researches/groups/group-000060-30952c636f68_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/tmpdir.py`
- Purpose: modern temporary-path fixture implementation centered on `pathlib.Path`.
- Important symbols/configuration: `TempPathFactory`, session fixture `tmp_path_factory`, function fixture `tmp_path`, stash key `tmppath_result_key`, ini `tmp_path_retention_count` and `tmp_path_retention_policy`.
- Dependencies: filesystem helpers from `.pathlib` (`make_numbered_dir`, cleanup helpers, lock timeout), `MonkeyPatch`, `Item`, `CollectReport`, `StashKey`.
- Integration role: creates per-session base temp dirs and per-test numbered subdirs, then optionally removes them depending on policy and test outcomes.
- Risks: base temp removal is destructive for user-specified `--basetemp`; ownership/permission checks are Unix-specific and may raise before tests run. Fixture cleanup is best-effort only.
- Study notes: `pytest_configure()` injects `_tmp_path_factory` onto `Config` for compatibility; `_mk_tmp()` sanitizes node names to at most 30 characters.
