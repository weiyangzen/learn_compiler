# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/finish-reverse-bkpt.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/finish-reverse-bkpt.c`
Reverse-finish test that routes `void_func` through a function pointer `funp` for platform-stable call behavior. The only meaningful state is `void_test`; the integration concern is return-site handling rather than data complexity.
