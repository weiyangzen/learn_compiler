# Research: sources/binutils-gdb/gas/testsuite/gas/mach-o/zerofill-1.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mach-o/zerofill-1.s`
Checks `.zerofill` syntax variations: unnamed section reservation, symbol+size, and symbol+size+alignment. Symbols `a` through `d` are ordinary globals placed after zero-fill directives, giving the file mixed content. Integration role is Mach-O BSS-style directive parsing and section emission.
