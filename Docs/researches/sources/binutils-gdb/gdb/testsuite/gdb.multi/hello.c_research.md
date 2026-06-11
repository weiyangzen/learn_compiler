# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/hello.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/hello.c`
Companion long-lived inferior with globals `hglob`/`glob`, routines `bar`, `hello`, `commonfun`, and a `hello_loop` spin. `main` mutates `glob`, calls shared-name helpers, then loops under `alarm(240)`. Depends on `exit`, `alarm`, `usleep`. Study note: like `goodbye.c`, symbol overlap seems intentional for multi-inferior disambiguation.
