# Research: sources/binutils-gdb/gas/testsuite/gas/mach-o/err-syms-3.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mach-o/err-syms-3.s`
Tests that even defined symbols cannot be `.weak_definition` outside sections of type `coalesced`. Symbols `a` and `b` are both in the default section and expected to error. Integration role is section-type gating for weak definitions.
