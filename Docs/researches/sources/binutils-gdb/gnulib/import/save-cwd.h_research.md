# Research: sources/binutils-gdb/gnulib/import/save-cwd.h

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/save-cwd.h`
Purpose: declare `struct saved_cwd { int desc; char *name; }` and its lifecycle functions. Integration role: tiny ABI contract between cwd-saving consumers and the implementation. Study note: ownership is simple but dual-mode: either `desc` or `name` may carry the saved state.
