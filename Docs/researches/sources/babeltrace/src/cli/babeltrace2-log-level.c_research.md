# Research: sources/babeltrace/src/cli/babeltrace2-log-level.c

Source group: `group-000010-d8f94f8403ee`
Grouped report: `Docs/researches/groups/group-000010-d8f94f8403ee_research.md`

## `sources/babeltrace/src/cli/babeltrace2-log-level.c`
Purpose: resolves effective CLI/library/module log levels from CLI defaults plus environment variables.

Important symbols/configuration: `set_auto_log_levels()` honors `BABELTRACE_DEBUG`, `BABELTRACE_VERBOSE`, `LIBBABELTRACE2_INIT_LOG_LEVEL`, `BABELTRACE_CLI_LOG_LEVEL`, and a fixed list of module env vars; default level is `BT_LOG_WARNING`.

Dependencies/integration/risk/study notes: integrates parsing with runtime logging and indirectly with library/plugin diagnostics; risk is global process-wide side effects via `bt_logging_set_global_level()` and `g_setenv()`, which can surprise embedded or multi-phase callers.
