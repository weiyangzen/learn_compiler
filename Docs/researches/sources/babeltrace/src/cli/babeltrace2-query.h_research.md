# Research: sources/babeltrace/src/cli/babeltrace2-query.h

Source group: `group-000010-d8f94f8403ee`
Grouped report: `Docs/researches/groups/group-000010-d8f94f8403ee_research.md`

## `sources/babeltrace/src/cli/babeltrace2-query.h`
Purpose: declaration of the CLI query helper.

Important symbols/configuration: exports `cli_query()` with explicit log level, interrupter, result, and fail-reason outputs.

Dependencies/integration/risk/study notes: small boundary header; behavior and retry policy live entirely in the implementation.
