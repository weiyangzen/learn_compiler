# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/terminal.py

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/terminal.py`
Purpose: pytest’s terminal UI/reporting plugin. It registers CLI/reporting options, translates reports into letters/words/colors, tracks collection/progress/warnings/stats, and prints headers, failures, warnings, short summaries, and final duration/status lines.

Important symbols/config: `pytest_addoption`, `getreportopt`, `pytest_report_teststatus`, `WarningReport`, and especially `TerminalReporter`, which owns `stats`, progress rendering, summary generation, and hook implementations for collection/session/test lifecycle. `console_output_style`, `--tb`, `--show-capture`, `-r`, verbosity, and warning toggles materially change behavior.

Dependencies/integration: deeply tied to pytest hook dispatch (`config.hook.*`), report objects (`BaseReport`, `CollectReport`, `TestReport`), terminal writer creation, path formatting, timing, and warning plumbing. It is the main sink for warning records emitted by `_pytest.warnings` and relies on other plugins to populate report fields like `wasxfail`, `sections`, and distributed execution metadata.

Risks/study notes: stateful rendering is fragile around TTY/non-TTY behavior, carriage-return rewrites, and xdist output paths. `summary_warnings` appears to set `_already_displayed_warnings = len(warning_reports)` instead of cumulative total, which is subtle to reason about if warnings are shown multiple times. Helper functions `_format_trimmed`, `_folded_skips`, `pluralize`, and `format_session_duration` are reusable formatting primitives worth tracing.
