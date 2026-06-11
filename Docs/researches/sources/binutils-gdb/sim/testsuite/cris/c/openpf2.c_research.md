# Research: sources/binutils-gdb/sim/testsuite/cris/c/openpf2.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/openpf2.c`
Minimal relative-path file-open test under `#sim: --sysroot=$srcdir/$subdir`; it succeeds if `openpf2.c` is readable from the simulator cwd/sysroot. Integration role is validating simulator `chdir` or relative-path rebasing rather than open flags.
