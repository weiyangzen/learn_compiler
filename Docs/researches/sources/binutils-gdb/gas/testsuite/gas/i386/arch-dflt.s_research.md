# Research: sources/binutils-gdb/gas/testsuite/gas/i386/arch-dflt.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-dflt.s`
Tests `.arch default` reset semantics by alternating `default` and `generic32` around several `cmov*` instructions. Important configuration symbols are the directives themselves; the risk is state not resetting cleanly across directive changes.
