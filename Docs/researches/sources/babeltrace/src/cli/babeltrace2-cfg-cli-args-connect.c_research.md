# Research: sources/babeltrace/src/cli/babeltrace2-cfg-cli-args-connect.c

Source group: `group-000010-d8f94f8403ee`
Grouped report: `Docs/researches/groups/group-000010-d8f94f8403ee_research.md`

## `sources/babeltrace/src/cli/babeltrace2-cfg-cli-args-connect.c`
Purpose: parses `--connect` CLI arguments into `bt_config_connection` objects and validates the resulting run-graph wiring before execution.

Important symbols/configuration: `cfg_connection_from_arg()` is the core parser for `UPSTREAM[.PORT]:DOWNSTREAM[.PORT]`; `validate_port_glob()` reserves `?` and `[` unless escaped; `normalize_glob_pattern()` canonicalizes `*`; `validate_connections()` chains endpoint existence, direction, connectivity, duplicate, and cycle checks.

Dependencies/integration/risk/study notes: depends on `bt_config`, `bt_config_component`, GLib `GPtrArray`/`GString`, and `bt_value` maps as set-like containers; integrates directly with `bt_config_cli_args_create_connections()` in CLI parsing; risks include recursive cycle detection cost on large graphs, hard requirement that every component be named/printable, and parser behavior being tightly coupled to escape handling in `bt_common_string_until()`.
