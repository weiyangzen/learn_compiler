# Research: sources/binutils-gdb/sim/testsuite/cris/c/seek3.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/seek3.c`
Regression test for signed `lseek` handling on 64-bit hosts: after reading a known string, `lseek(fd, -30, SEEK_CUR)` must land at offset `36` and expose the substring `"correct"`. Integration role is ABI correctness for negative relative offsets.
