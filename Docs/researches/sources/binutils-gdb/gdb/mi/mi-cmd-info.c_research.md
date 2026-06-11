# Research: sources/binutils-gdb/gdb/mi/mi-cmd-info.c

Source group: `group-000329-ae5bd5ed3884`
Grouped report: `Docs/researches/groups/group-000329-ae5bd5ed3884_research.md`

## `sources/binutils-gdb/gdb/mi/mi-cmd-info.c`
- Purpose: implements small MI information commands for Ada exceptions, MI command existence, and OS data.
- Important symbols/config: `mi_cmd_info_ada_exceptions`, `mi_cmd_info_gdb_mi_command`, `mi_cmd_info_os`.
- Dependencies: Ada exception enumeration, MI command lookup, `info_osdata`.
- Integration role: lightweight MI query layer for existing subsystems.
- Risks: minimal; `-info-gdb-mi-command` only reports existence, not metadata/capabilities.
- Study notes: `mi_cmd_lookup` is the bridge from MI command name strings to the runtime command registry.
