# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-trap.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-trap.s`
Checks synonym handling for trap-on-false mnemonics: generic `trapf` and ColdFire-specific `tpf`, each in plain, `.w`, and `.l` immediate forms. Dependency is purely mnemonic aliasing in the m68k backend. Study note: this is mostly about parser naming compatibility, not control-flow behavior.
