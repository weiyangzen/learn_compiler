# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/logging.py

Source group: `group-000049-b4c85e9cce88`
Grouped report: `Docs/researches/groups/group-000049-b4c85e9cce88_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/logging.py`
- Purpose: logging capture/live logging/file logging plugin plus the `caplog` fixture implementation.
- Important symbols/config: CLI/ini options for `log_level`, `log_format`, `log_cli*`, `log_file*`, and `log_auto_indent`; core classes are `ColoredLevelFormatter`, `PercentStyleMultiline`, `LogCaptureHandler`, `LogCaptureFixture`, and `LoggingPlugin`. State is stored on items via `caplog_handler_key` and `caplog_records_key`.
- Dependencies/integration/risk: wraps session/collection/runtest hooks with `catching_logs`, adds per-phase report sections, and coordinates with `TerminalReporter` and `CaptureManager` for live output. Risks include root logger mutation, forced `verbose=1` when live logging is enabled, handler failures intentionally surfacing as test failures, and experimental APIs like `set_log_path`/color-level customization.
