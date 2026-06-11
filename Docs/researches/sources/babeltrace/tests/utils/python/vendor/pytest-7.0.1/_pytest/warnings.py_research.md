# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/warnings.py

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/warnings.py`
Purpose: warning capture/filtering plugin for config, collection, runtest, terminal summary, and session finish phases.

Important symbols/config: `catch_warnings_for_item` applies ini/CLI/mark-based warning filters, forces deprecations visible by default when Python warnoptions are unset, escalates `PytestRemovedIn7Warning` to errors, and replays captured warnings via `pytest_warning_captured` and `pytest_warning_recorded` historic hooks. `warning_record_to_str` turns a `WarningMessage` into formatted text.

Dependencies/integration: uses `apply_warning_filters`, `parse_warning_filter`, hookwrappers on session/runtest phases, and `TerminalReporter` only for typing/reference. It feeds `TerminalReporter.pytest_warning_recorded`, which stores `WarningReport`s for summaries.

Risks/study notes: the code emits both old and new warning hooks for compatibility. Mark-based filters are applied after global filters for each item, and warnings captured during terminal summary/session finish are intentionally treated as `"config"`-time warnings.
