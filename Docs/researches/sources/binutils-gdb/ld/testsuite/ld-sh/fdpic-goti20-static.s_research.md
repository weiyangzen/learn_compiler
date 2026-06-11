# Research: sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-goti20-static.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-goti20-static.s`
Static executable version of the `@GOT` immediate test. `_start` accesses data object `foo` through a GOT entry; `foo` is a 4-byte object initialized to `1`. Integration role is verifying static FDPIC GOT handling for data symbols. Study note: this is the cleanest SH FDPIC data-symbol case in the set.
