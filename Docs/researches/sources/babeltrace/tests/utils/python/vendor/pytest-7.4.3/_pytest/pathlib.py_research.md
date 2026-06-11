# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/pathlib.py

Source group: `group-000059-f2c6cbcf4de4`
Grouped report: `Docs/researches/groups/group-000059-f2c6cbcf4de4_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/pathlib.py`
- Purpose: shared filesystem/import utilities for pytest, covering temp-dir lifecycle, safe recursive traversal/removal, path matching, and importing test modules from paths.
- Key symbols/config: deletion/cleanup helpers `rm_rf`, `on_rm_rf_error`, numbered-dir helpers `make_numbered_dir`, lockfile helpers `create_cleanup_lock/cleanup_numbered_dir`, matching helpers `fnmatch_ex/parts/bestrelpath`, traversal `scandir/visit/copytree`, and import logic `ImportMode`, `ImportPathMismatchError`, `import_path`, `module_name_from_path`, `insert_missing_modules`, `resolve_package_path`.
- Dependencies/integration: underpins test discovery/import in `_pytest.python`, temp-dir handling in `pytester`, and skip behavior via `_pytest.outcomes.skip`; uses `importlib`, `pathlib`, `shutil`, `atexit`, and platform-specific Windows handling.
- Risks/study notes: numbered-dir cleanup is explicitly best-effort and race-tolerant; `prepend`/`append` import modes permanently mutate `sys.path`, while `importlib` mode synthesizes intermediate modules in `sys.modules`; import mismatch protection can be disabled with `PY_IGNORE_IMPORTMISMATCH=1`.
