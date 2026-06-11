# Research: sources/binutils-gdb/gdbsupport/gdb_argv_vec.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/gdb_argv_vec.h`
Move-only owner for `std::vector<char *>` that frees contained strings via `free_vector_argv` on destruction and assignment. It is aimed at `execve`-style argument vectors; risk is that it owns strings but does not append a trailing `NULL`, so callers must know whether the target API needs one.
