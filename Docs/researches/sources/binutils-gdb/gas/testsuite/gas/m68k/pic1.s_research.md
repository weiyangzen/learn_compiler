# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/pic1.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/pic1.s`
Minimal PIC syntax test comparing `%pc@(_i)` with `%pc@(_i-.)` in `leal` instructions. Symbol `_foo` anchors a callable entry point. Integration role is to verify equivalent-looking PIC expressions are both accepted; study note: it isolates parser/reloc handling without extra noise.
