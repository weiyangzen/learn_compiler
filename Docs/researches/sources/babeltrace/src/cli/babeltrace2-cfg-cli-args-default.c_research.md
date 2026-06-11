# Research: sources/babeltrace/src/cli/babeltrace2-cfg-cli-args-default.c

Source group: `group-000010-d8f94f8403ee`
Grouped report: `Docs/researches/groups/group-000010-d8f94f8403ee_research.md`

## `sources/babeltrace/src/cli/babeltrace2-cfg-cli-args-default.c`
Purpose: small wrapper providing default CLI parsing behavior for the main executable.

Important symbols/configuration: `bt_config_cli_args_create_with_default()` forwards to `bt_config_cli_args_create()` with both omit flags set to `false` and no initial plugin paths.

Dependencies/integration/risk/study notes: integrates `main()` with the general parser; no logic beyond default policy selection, so risk is only if callers assume different plugin-path defaults.
