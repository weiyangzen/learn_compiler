# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/logging.py

Source group: `group-000058-055c27ac9814`
Grouped report: `Docs/researches/groups/group-000058-055c27ac9814_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/logging.py`
- Purpose: pytest logging capture/live logging plugin, including `caplog` fixture, per-phase log capture, file logging, CLI logging, formatting, and logger disabling.
- Important symbols/config:
  - `pytest_addoption()` defines full logging config surface: `--log-level`, `--log-format`, `--log-date-format`, `log_cli`, file logging variants, `--log-auto-indent`, `--log-disable`.
  - `LogCaptureHandler` stores both `LogRecord`s and rendered text.
  - `LogCaptureFixture` backs the `caplog` fixture API.
  - `LoggingPlugin` registers handlers and wraps session/collection/runtest hooks.
  - Formatter stack: `DatetimeFormatter`, `ColoredLevelFormatter`, `PercentStyleMultiline`.
- Dependencies/integration:
  - Registered at `pytest_configure()` as `"logging-plugin"`.
  - Uses `CaptureManager` and `TerminalReporter` for live logging behavior.
  - Stores phase-separated records in `item.stash` via `caplog_handler_key` and `caplog_records_key`.
- Notable implementation details:
  - `PercentStyleMultiline` can auto-indent multiline log messages based on formatted prefix width or a fixed integer.
  - `catching_logs` temporarily attaches handlers and can lower root logger threshold.
  - Live logging handler disables stdout/stderr capture while emitting terminal output.
  - `LogCaptureFixture.set_level()` and `at_level()` also undo global `logging.disable()` suppression when needed.
- Risks:
  - Logger disabling via `logger.disabled = True` is global and persistent for the session unless another component changes it back.
  - `LogCaptureHandler.handleError()` deliberately re-raises formatting/emit failures when `logging.raiseExceptions` is on, turning bad logging into test failures.
  - Live logging mutates `config.option.verbose` to keep output readable.
- Study notes:
  - Core runtime path is `LoggingPlugin._runtest_for()` for per-phase capture and `_LiveLoggingStreamHandler.emit()` for terminal behavior.
  - `caplog` reads directly from `item.stash`, so teardown cleanup ordering matters.
