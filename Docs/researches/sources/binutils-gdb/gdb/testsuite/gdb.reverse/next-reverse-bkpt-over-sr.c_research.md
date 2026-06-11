# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/next-reverse-bkpt-over-sr.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/next-reverse-bkpt-over-sr.c`
Tests reverse-next over a function-pointer call to `callee`, again motivated by PowerPC call behavior. Global `myglob` increments in `callee`; the only real complexity is ensuring the call shape is stable across targets.
