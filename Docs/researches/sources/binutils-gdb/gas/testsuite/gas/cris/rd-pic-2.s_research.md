# Research: sources/binutils-gdb/gas/testsuite/gas/cris/rd-pic-2.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-pic-2.s`
Purpose: regression test that `movs.w symbol:GOT16`/`GOTPLT16` with large symbol distances does not cause premature assembler rejection. `.space 65536,0` forces a large offset. Integration role: relocations should carry size semantics without front-end range rejection.
