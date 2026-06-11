# Research: sources/binutils-gdb/gdb/source.h

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/source.h`
Public interface for GDB source lookup/listing machinery. It exposes `openp` flags (`OPF_TRY_CWD_FIRST`, `OPF_SEARCH_IN_PATH`, `OPF_RETURN_REALPATH`), path management helpers, current-source getters/setters, source-file resolution (`find_and_open_source`, `find_source_or_rewrite`, `open_source_file`), display helpers, listing APIs, and `source_lines_range`. Integration-wise this is the contract used by CLI/UI, symtab consumers, and target/line display code; study notes: comments clarify an important convention that `find_and_open_source` returns negative `errno` via `scoped_fd` on failure, and that `print_source_lines` callers must compute the stop line themselves unless using `source_lines_range`.
