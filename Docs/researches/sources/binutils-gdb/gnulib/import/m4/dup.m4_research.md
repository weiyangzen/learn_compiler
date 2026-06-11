# Research: sources/binutils-gdb/gnulib/import/m4/dup.m4

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/m4/dup.m4`
Configures whether `dup` needs replacement, primarily for gnulib `fchdir` bookkeeping or broken behavior on directory fds (notably OS/2 kLIBC). The main macro `gl_FUNC_DUP` runs a runtime test and sets `REPLACE_DUP` on failure. It integrates into file-descriptor portability wrappers. Risk is low-to-moderate because runtime behavior around directory descriptors is platform-specific.
