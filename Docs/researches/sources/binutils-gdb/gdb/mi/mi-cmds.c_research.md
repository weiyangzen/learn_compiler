# Research: sources/binutils-gdb/gdb/mi/mi-cmds.c

Source group: `group-000329-ae5bd5ed3884`
Grouped report: `Docs/researches/groups/group-000329-ae5bd5ed3884_research.md`

## `sources/binutils-gdb/gdb/mi/mi-cmds.c`
- Purpose: runtime MI command registry and dispatch support.
- Important symbols/config: global `mi_cmd_table`; concrete command classes `mi_command_mi` and `mi_command_cli`; registry helpers `insert_mi_cmd_entry`, `remove_mi_cmd_entry`, `remove_mi_cmd_entries`; `add_builtin_mi_commands()` populates the full built-in MI command set.
- Dependencies: `mi_parse`, `mi_execute_cli_command`, unordered string map, notification suppression flags from `mi-main.h`.
- Integration role: this is the registration hub that binds MI command names to implementations and classifies commands as native-MI versus CLI-backed.
- Risks: many commands still route through CLI shims, so MI behavior can inherit CLI parsing/output quirks; `preserve_user_selected_context` relies on a convention tying context changes to notification-suppression pointers.
- Study notes: the command-table population list is the authoritative inventory of built-in MI operations visible in this subset.
