# Research: sources/binutils-gdb/sim/testsuite/cris/c/readlink1.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/readlink1.c`
Checks that `readlink(argv[0], ...)` on a non-symlink executable fails with `EINVAL`. The study note is its explicit dependence on test setup not invoking the program through an actual symlink.
