# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/getresuid-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/getresuid-reverse.c`
Calls `getresuid` and `getresgid` between markers, writing into globals preset to `-1`. Integration role is validating reverse recording of credential-returning syscalls; portability risk is GNU/Linux-specific APIs.
