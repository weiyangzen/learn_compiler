# Research: sources/babeltrace/src/cli/babeltrace2-cfg-cli-args.h

Source group: `group-000010-d8f94f8403ee`
Grouped report: `Docs/researches/groups/group-000010-d8f94f8403ee_research.md`

## `sources/babeltrace/src/cli/babeltrace2-cfg-cli-args.h`
Purpose: public API and status codes for building `bt_config` from CLI arguments.

Important symbols/configuration: `enum bt_config_cli_args_status` distinguishes success, hard parse failure, and info-only exits; `bt_config_cli_args_create()` accepts omit flags, initial plugin paths, and an interrupter.

Dependencies/integration/risk/study notes: central contract between `main()` and parsing code; the explicit `INFO_ONLY` state is important because help/version paths are not errors and do not produce configs.
