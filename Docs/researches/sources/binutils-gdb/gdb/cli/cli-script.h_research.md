# Research: sources/binutils-gdb/gdb/cli/cli-script.h

Source group: `group-000289-985783d0fdab`
Grouped report: `Docs/researches/groups/group-000289-985783d0fdab_research.md`

## `sources/binutils-gdb/gdb/cli/cli-script.h`
- Purpose: declares the command-scripting data model and public entry points.
- Important symbols: `misc_command_type` and `command_control_type` enumerate parse/execution node kinds; `command_line` is the linked/nested AST node with `body_list_0`/`body_list_1` for compound statements and `control_u.compile` for compile-specific state; `counted_command_line` and `command_line_up` give shared/unique ownership; `command_lines_deleter` routes deletion through `free_command_lines`.
- Dependencies: includes compile-scope enums, `function_view`, and shared ownership utilities; execution APIs depend on `ui_out`, `cmd_list_element`, and the broader CLI engine.
- Integration role: provides the stable interface used by breakpoint code, top-level CLI, and script readers/executors to pass around parsed command trees.
- Risks: `command_line` destruction frees `line` with `xfree`, so all stored lines must come from compatible allocators. Shared ownership of nested command lists makes aliasing intentional; mutation while executing needs care.
- Study notes: `commands_equal` is explicitly conservative for compile commands because `scope_data` is just a `void *`; a `false` result can mean “possibly changed,” not proven difference.
