# Research: sources/binutils-gdb/gdb/testsuite/gdb.guile/scm-objfile-script.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.guile/scm-objfile-script.c`
Companion C program defining `struct ss`, initializer `init_ss`, and a `main` that populates a local `ss` then stops. It exists so the Guile objfile script has a matching type and value to pretty-print; the dependency is conceptual, not through direct code linkage.
