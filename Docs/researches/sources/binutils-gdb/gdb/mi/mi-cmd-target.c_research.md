# Research: sources/binutils-gdb/gdb/mi/mi-cmd-target.c

Source group: `group-000329-ae5bd5ed3884`
Grouped report: `Docs/researches/groups/group-000329-ae5bd5ed3884_research.md`

## `sources/binutils-gdb/gdb/mi/mi-cmd-target.c`
- Purpose: implements MI remote file transfer/delete commands.
- Important symbols/config: `mi_cmd_target_file_get`, `mi_cmd_target_file_put`, `mi_cmd_target_file_delete`.
- Dependencies: `remote.h` functions `remote_file_get`, `remote_file_put`, `remote_file_delete`; `mi_getopt` is only used here to reject options and enforce exact positional arity.
- Integration role: thin MI command layer over remote target filesystem operations.
- Risks: no extra validation beyond arity; all semantics/errors come from remote target support.
- Study notes: these handlers are intentionally minimal wrappers.
