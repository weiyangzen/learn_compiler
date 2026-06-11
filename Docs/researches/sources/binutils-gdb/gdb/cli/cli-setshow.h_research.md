# Research: sources/binutils-gdb/gdb/cli/cli-setshow.h

Source group: `group-000289-985783d0fdab`
Grouped report: `Docs/researches/groups/group-000289-985783d0fdab_research.md`

## `sources/binutils-gdb/gdb/cli/cli-setshow.h`
- Purpose: public declarations for `set/show` parsing and execution helpers.
- Important symbols: overloads of `parse_cli_boolean_value`, `parse_cli_var_integer`, `parse_cli_var_enum`, plus `do_set_command`, `do_show_command`, `get_setshow_command_value_string`, and `cmd_show_list`.
- Dependencies: relies on `var_types`, `literal_def`, `LONGEST`, `setting`, and `cmd_list_element`.
- Integration role: consumed by general CLI code and by the option parser so both pathways use identical boolean/integer/enum semantics.
- Risks: `parse_cli_var_integer` behavior depends on `expression`; callers parsing mixed option streams must not enable expression parsing unless the rest of the line is meant to belong to the expression.
- Study notes: the header comments document a key design point: command-option parsing cannot safely use full expression parsing because later tokens may be other options or operands.
