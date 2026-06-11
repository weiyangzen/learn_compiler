# Research: sources/binutils-gdb/gdb/cli/cli-script.c

Source group: `group-000289-985783d0fdab`
Grouped report: `Docs/researches/groups/group-000289-985783d0fdab_research.md`

## `sources/binutils-gdb/gdb/cli/cli-script.c`
- Purpose: implements CLI scripting/control-flow features such as `if`, `while`, `commands`, `define`, `document`, `python`, `guile`, and command-list execution/printing.
- Important symbols: `command_nest_depth` and `print_command_trace` drive `set trace-commands` style output; `user_args` plus `user_args_stack` implement `$argN`/`$argc` substitution for user-defined commands; `process_next_line` parses control-structure syntax into `command_line` nodes; `recurse_read_control_structure` builds nested command trees; `execute_control_command_1` executes each control node.
- Dependencies: ties into command parsing/registration (`cli-decode.h`, `command.h`), expression evaluation (`parse_expression`, `value_true`), interpreter switching (`interps.h`), extension-language execution (`python`, `guile`, compile), UI/prompt handling, and hook execution.
- Integration role: this is the execution engine for nontrivial CLI macros and breakpoint command lists. It turns interactive or sourced text into `command_line` trees and later interprets them with correct nesting, tracing, and argument substitution.
- Risks: recursion depth is guarded for reading (`control_level >= 254`) and user-command calls (`max_user_call_depth`), but deeply nested or recursive definitions still fail at runtime. `user_args::insert_args` does raw textual substitution, so quoting semantics depend on caller text. Compile-scope equality later relies on raw pointers.
- Study notes: Python/compile bodies intentionally preserve indentation/spacing differently from normal CLI commands; `while-stepping` stores its full original line to preserve frontend-visible text; MI execution temporarily swaps to console `ui_out`.
