# Research: sources/babeltrace/src/cli/babeltrace2-query.c

Source group: `group-000010-d8f94f8403ee`
Grouped report: `Docs/researches/groups/group-000010-d8f94f8403ee_research.md`

## `sources/babeltrace/src/cli/babeltrace2-query.c`
Purpose: wraps Babeltrace query execution with CLI-specific logging, retry, interruption, and fail-reason reporting.

Important symbols/configuration: `cli_query()` creates a `bt_query_executor`, sets logging level, optionally installs an interrupter, retries on `BT_QUERY_EXECUTOR_QUERY_STATUS_AGAIN` with fixed 100 ms sleep, and maps status to human-readable fail reasons.

Dependencies/integration/risk/study notes: used by query command and runtime helpers like CTF metadata / LTTng-live session listing; main risks are polling-based retry behavior and the narrow status mapping, but control flow is clear and localized.
