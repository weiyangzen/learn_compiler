# Research: sources/binutils-gdb/gdb/debuginfod-support.h

Source group: `group-000295-61e662afa730`
Grouped report: `Docs/researches/groups/group-000295-61e662afa730_research.md`

## `sources/binutils-gdb/gdb/debuginfod-support.h`
Purpose: declarations for debuginfod query helpers. It documents the expected build-id formats, path semantics for source queries, return convention (`scoped_fd` with negative errno on failure), and the four supported artifact types. Dependencies are minimal: `scoped_fd` and `unique_xmalloc_ptr<char>` output paths. Integration role: stable interface for other GDB subsystems to request downloaded artifacts without depending on libdebuginfod details. Risk/study note: callers must handle `-ENOSYS` both for “feature not compiled” and “section query not supported”.
