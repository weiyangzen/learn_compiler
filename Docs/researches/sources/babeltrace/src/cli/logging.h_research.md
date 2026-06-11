# Research: sources/babeltrace/src/cli/logging.h

Source group: `group-000010-d8f94f8403ee`
Grouped report: `Docs/researches/groups/group-000010-d8f94f8403ee_research.md`

## `sources/babeltrace/src/cli/logging.h`
Purpose: CLI-local logging facade adding error-cause accumulation on top of base logging macros.

Important symbols/configuration: exposes `bt_cli_log_level`; `BT_CLI_LOG_AND_APPEND`, `BT_CLI_LOGE_APPEND_CAUSE`, and `BT_CLI_LOGW_APPEND_CAUSE` both log and append to the current thread’s Babeltrace error object.

Dependencies/integration/risk/study notes: used throughout CLI parsing/execution; important study point is that user-facing errors are intentionally composed through thread-local error causes, not only stderr logging.
