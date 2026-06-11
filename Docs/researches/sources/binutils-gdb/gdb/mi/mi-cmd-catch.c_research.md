# Research: sources/binutils-gdb/gdb/mi/mi-cmd-catch.c

Source group: `group-000329-ae5bd5ed3884`
Grouped report: `Docs/researches/groups/group-000329-ae5bd5ed3884_research.md`

## `sources/binutils-gdb/gdb/mi/mi-cmd-catch.c`
- Purpose: implements MI catchpoint commands for Ada exceptions/asserts/handlers, shared-library load/unload, and generic exception events (`throw`, `rethrow`, `catch`).
- Important symbols/config: per-command parsers (`mi_cmd_catch_assert`, `mi_cmd_catch_exception`, `mi_cmd_catch_handlers`, `mi_cmd_catch_load`, `mi_cmd_catch_unload`); common helpers `mi_catch_load_unload` and `mi_cmd_catch_exception_event`.
- Dependencies: Ada-specific core APIs (`ada-lang.h`), breakpoint/catchpoint creation APIs (`create_ada_exception_catchpoint`, `add_solib_catchpoint`, `catch_exception_event`), and shared breakpoint reporting via `setup_breakpoint_reporting`.
- Integration role: MI façade over several distinct GDB catchpoint subsystems.
- Risks: some commands intentionally reject trailing positional args; `-catch-exception` enforces `-e` and `-u` mutual exclusion; unlike `break-insert`, generic exception-event handler does not reject extra non-option args in this file, so semantics rely on lower layers and option parsing discipline.
- Study notes: good example of MI handlers that are thin wrappers over specialized debugger subsystems rather than general location parsing.
