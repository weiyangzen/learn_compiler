# Research: sources/binutils-gdb/gnulib/import/dup.c

Source group: `group-000419-f80d3b759cd8`
Grouped report: `Docs/researches/groups/group-000419-f80d3b759cd8_research.md`

## `sources/binutils-gdb/gnulib/import/dup.c`
Purpose: replacement `rpl_dup` with Windows and kLIBC defensive paths, plus gnulib directory-fd tracking. Important pieces are `dup_nothrow`, MSVC invalid-parameter handling, kLIBC directory fallback via `__libc_Back_ioFHToPath`, and `_gl_register_dup`. Integration role is normalized duplication semantics across libc quirks and fd metadata bookkeeping. Risk: platform branches are nontrivial, especially for directory descriptors on kLIBC.
