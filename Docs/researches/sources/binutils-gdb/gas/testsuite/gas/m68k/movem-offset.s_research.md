# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/movem-offset.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/movem-offset.s`
Checks `movem.l` with non-zero displacements, both with raw bitmask syntax `#1148` and explicit register lists `%d0-%d7/%a0-%a1`. Integration role is to ensure the earlier mode-5 zero-offset optimization does not break genuine displaced forms. Risk/study: numeric mask readability is low, so the register-list lines are the clearer reference.
