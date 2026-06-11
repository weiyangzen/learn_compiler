# Research: sources/binutils-gdb/gdb/cli/cli-setshow.c

Source group: `group-000289-985783d0fdab`
Grouped report: `Docs/researches/groups/group-000289-985783d0fdab_research.md`

## `sources/binutils-gdb/gdb/cli/cli-setshow.c`
- Purpose: implements generic `set`/`show` command behavior for GDB settings across booleans, integers, enums, strings, filenames, colors, and auto booleans.
- Important symbols: `parse_cli_boolean_value`, `parse_cli_var_integer`, and `parse_cli_var_enum` are shared parsing helpers used both by `set/show` and the option framework; `do_set_command` updates a `setting`, invokes callbacks, and notifies interpreters; `get_setshow_command_value_string` serializes a setting back to user-visible text; `cmd_show_list` recursively prints grouped show commands.
- Dependencies: uses `setting`/`var_types`/`literal_def` from `command.h`, numeric parsing from `cli-utils.h`, color parsing helpers, interpreter notifications from `interps.h`, and UI output formatting/styling.
- Integration role: centralizes almost all stateful CLI parameter mutation and reporting, so higher-level command registration helpers only need to attach metadata and backing storage.
- Risks: string parsing differs by type (`var_string` interprets escapes, `var_string_noescape` does not, filename variants trim/expand), so choosing the wrong `var_type` changes semantics materially. `do_set_command` reconstructs full setting names by walking prefix links; this assumes correct prefix wiring.
- Study notes: extra numeric literals are dual-purpose: accepted input aliases and preferred display strings. Observer notification is suppressed for maintenance/obscure classes via `notify_command_param_changed_p`.
