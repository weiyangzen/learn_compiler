# Research: sources/binutils-gdb/gdb/mi/mi-cmds.h

Source group: `group-000329-ae5bd5ed3884`
Grouped report: `Docs/researches/groups/group-000329-ae5bd5ed3884_research.md`

## `sources/binutils-gdb/gdb/mi/mi-cmds.h`
- Purpose: public MI command registry/dispatch declarations plus per-command prototypes.
- Important symbols/config: `print_values` enum; `mi_cmd_argv_ftype`; abstract base `mi_command`; registry APIs; `mi_simple_type_p`.
- Dependencies: `function-view`, `scoped_restore`, `mi-main.h`.
- Integration role: common contract between MI command implementations, parser/dispatcher code, and external extensions that may register/remove MI commands.
- Risks: the header exposes many command prototypes, so it is a central compile-time dependency; `mi_command::preserve_user_selected_context` encodes policy in terms of a specific suppression pointer comparison, which is clever but non-obvious.
- Study notes: useful map of the MI surface area present in this build.
