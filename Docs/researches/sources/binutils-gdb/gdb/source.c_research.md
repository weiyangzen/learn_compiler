# Research: sources/binutils-gdb/gdb/source.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/source.c`
Implements GDB’s source-file discovery, path rewriting, current-source state, and CLI-facing source listing/search commands. Key state is global or per-`program_space`: `source_path`, `substitute_path_rules`, `current_source_location`, `lines_to_list`, `source_open`, and list-position trackers (`first_line_listed`, `last_line_listed`); core entry points are `openp`, `find_and_open_source`, `open_source_file`, `symtab_to_fullname`, `print_source_lines_base`, and the `INIT_GDB_FILE(source)` command registration block. Dependencies span symtabs/objfiles, path/file helpers, `g_source_cache`, UI output, debuginfod/build-id lookup, line decoding, and observers; integration role is “policy layer” between debug info file names and actual readable source text. Risks/study notes: heavy reliance on mutable global state and cached fullname/source data means path-setting and substitute-path changes must call `forget_cached_source_info`; `add_path` still uses `char *` mutation/dup-removal logic and is explicitly called out as hard to modernize; source access can intentionally degrade to filename/line-only output when `source_open` is false or open fails.
