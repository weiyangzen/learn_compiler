# Research: sources/babeltrace/src/cli/babeltrace2-cfg-cli-args.c

Source group: `group-000010-d8f94f8403ee`
Grouped report: `Docs/researches/groups/group-000010-d8f94f8403ee_research.md`

## `sources/babeltrace/src/cli/babeltrace2-cfg-cli-args.c`
Purpose: central CLI parser and command-to-configuration translator for `convert`, `run`, `query`, `help`, and `list-plugins`.

Important symbols/configuration: `plugin_comp_cls_names()` parses `[NAME:]TYPE.PLUGIN.CLS`; `bt_config_*_create()` builds per-command configs; `names_from_arg()`/`fields_from_arg()` parse legacy text-sink shorthands; `parse_next_item()` wraps `argpar`; `bt_config_run_from_args()` parses explicit graph construction; `bt_config_convert_from_args()` rewrites legacy/implicit convert syntax into synthesized `run` arguments and components, including auto-discovery, implicit muxer/trimmer/debug-info/sinks, `--run-args`, and LTTng-live/CTF metadata special cases; `bt_config_cli_args_create()` handles top-level options, command dispatch, log-level defaults, and plugin-path assembly.

Dependencies/integration/risk/study notes: depends heavily on `argpar`, `bt_value`, parameter parsing, plugin-loading helpers, auto-discovery, and log-level helpers; it is the CLI’s semantic hub and feeds all later execution paths via `bt_config`; main risks are complexity and statefulness in convert’s two-pass parsing, implicit component naming/ordering rules, duplicated option semantics between top-level and convert, and many memory/error paths that must stay synchronized with GLib/Babeltrace ownership rules.
