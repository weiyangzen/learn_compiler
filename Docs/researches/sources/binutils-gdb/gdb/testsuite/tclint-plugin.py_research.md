# Research: sources/binutils-gdb/gdb/testsuite/tclint-plugin.py

Source group: `group-000394-0aa5e7ae9043`
Grouped report: `Docs/researches/groups/group-000394-0aa5e7ae9043_research.md`

## `sources/binutils-gdb/gdb/testsuite/tclint-plugin.py`
Purpose: custom `tclint` command schema describing GDB testsuite Tcl commands whose arguments contain embedded Tcl scripts. Important symbols: `_script_args`, `_script_last_arg`, many per-command adapters such as `_with_set`, `_require`, `Term::with_tuiterm`, and final `commands = commands_schema({...})`. Dependencies: `tclint.commands.checks.CommandArgError`, `tclint.commands.schema.commands_schema`, and the parser object’s `parse_script`. Integration: teaches the linter which argument positions must be recursively parsed as Tcl code, improving lint quality for testsuite macros/wrappers. Risks/study notes: this is a manually curated command table, so command renames/arity changes can silently desynchronize linting; `_require` is intentionally more permissive and parses every argument as script content.
