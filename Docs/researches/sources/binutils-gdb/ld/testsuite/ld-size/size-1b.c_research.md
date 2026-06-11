# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-1b.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-1b.c`
Consumer side for hidden `bar@SIZE`. It declares `extern char size_of_bar __asm__("bar@SIZE")` and exports `bar_size = &size_of_bar`. Integration is pure size-relocation materialization into data. Study note: there is no direct access to `bar`, only to its size symbol alias.
