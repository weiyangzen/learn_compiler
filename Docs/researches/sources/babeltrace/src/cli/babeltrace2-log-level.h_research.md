# Research: sources/babeltrace/src/cli/babeltrace2-log-level.h

Source group: `group-000010-d8f94f8403ee`
Grouped report: `Docs/researches/groups/group-000010-d8f94f8403ee_research.md`

## `sources/babeltrace/src/cli/babeltrace2-log-level.h`
Purpose: small log-level utility header for the CLI.

Important symbols/configuration: defines `ENV_BABELTRACE_CLI_LOG_LEVEL`, inline `logging_level_min()`, and declares `set_auto_log_levels()`.

Dependencies/integration/risk/study notes: used broadly by parser and main execution; `logging_level_min()` treats `-1` as “unset”, which is central to how top-level and command-level verbosity options compose.
