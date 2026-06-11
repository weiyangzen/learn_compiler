# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/pytester.py

Source group: `group-000059-f2c6cbcf4de4`
Grouped report: `Docs/researches/groups/group-000059-f2c6cbcf4de4_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/pytester.py`
- Purpose: pytest’s own black-box/integration testing harness, providing temp workspaces, file creation helpers, inline/subprocess execution, hook recording, and output matching.
- Key symbols/config: options `--lsof` and `--runpytest`, ini `pytester_example_dir`, `LsofFdLeakChecker`, fixtures `_pytest`, `pytester`, `_sys_snapshot`, `_config_for_test`, result types `RecordedHookCall`, `HookRecorder`, `RunResult`, and the main helper class `Pytester`.
- Dependencies/integration: composes many internals including `Config`, `Session`, `MonkeyPatch`, collectors/items, capture, temp-path factory, `make_numbered_dir`, and optional `pexpect`; it is the main consumer-facing API for testing pytest plugins.
- Risks/study notes: heavy global-state management is central here (`cwd`, `sys.path`, `sys.modules`, env vars), so snapshots/finalizers are critical; `runpytest_subprocess` only forwards string plugin names and only injects the first one with `-p`; `RunResult.parse_summary_nouns` depends on terminal-summary text shape, so it is intentionally coupled to reporter output.
