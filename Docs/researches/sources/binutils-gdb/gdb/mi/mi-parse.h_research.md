# Research: sources/binutils-gdb/gdb/mi/mi-parse.h

Source group: `group-000330-12dbb28d654a`
Grouped report: `Docs/researches/groups/group-000330-12dbb28d654a_research.md`

## `sources/binutils-gdb/gdb/mi/mi-parse.h`
- Purpose: declaration of the MI parse object and timestamp/command-type metadata.
- Important symbols/config: `mi_timestamp`, `mi_command_type`, and `mi_parse` fields like `command`, `token`, `cmd`, `argv/argc`, `all`, `thread_group`, `thread`, `frame`, and `language`.
- Dependencies: `run-time-clock`, `chrono`, and `mi-cmds.h`.
- Integration role: shared data model passed from parser to dispatcher; carries both raw command identity and normalized user-selected context.
- Risks: `cmd_start` is a raw pointer owned externally; `argv` lifetime is managed manually; copy is disabled, so callers must respect move/ownership patterns.
- Study notes: read this before `mi-main.c`; it defines exactly what command-scoping state MI commands are allowed to consume.
