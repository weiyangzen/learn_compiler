# Research: sources/binutils-gdb/gdb/mi/mi-cmd-file.c

Source group: `group-000329-ae5bd5ed3884`
Grouped report: `Docs/researches/groups/group-000329-ae5bd5ed3884_research.md`

## `sources/binutils-gdb/gdb/mi/mi-cmd-file.c`
- Purpose: implements MI file/source/shared-library introspection commands.
- Important symbols/config: `mi_cmd_file_list_exec_source_file`, `mi_cmd_file_list_exec_source_files`, `mi_cmd_file_list_shared_libraries`; supports regex filtering and optional grouping by objfile for source files.
- Dependencies: source/symtab/progspace/solib APIs, `info_sources_worker`, `mi_output_solib_attribs`.
- Integration role: emits structured MI views over current execution source location, known source files, and current shared-library list.
- Risks: current source file command errors if no symtab is available; shared-library regex validation uses legacy `re_comp/re_exec` globals; source-file filtering behavior depends on `info_sources_filter` matching mode.
- Study notes: source-file listing is delegated almost entirely to core worker code, while MI just parses flags and shapes the output.
