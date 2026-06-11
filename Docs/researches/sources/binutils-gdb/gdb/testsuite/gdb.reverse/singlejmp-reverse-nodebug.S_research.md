# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/singlejmp-reverse-nodebug.S

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/singlejmp-reverse-nodebug.S`
Optimized no-debug assembly for `nodebug`, consisting essentially of `rep; ret`, preserved as emitted object text. Its role is to give the main reverse-jump test a symbol with no line info, stressing stepping across mixed debug/no-debug code.
