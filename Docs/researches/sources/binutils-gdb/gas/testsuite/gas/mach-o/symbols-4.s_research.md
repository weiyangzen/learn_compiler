# Research: sources/binutils-gdb/gas/testsuite/gas/mach-o/symbols-4.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mach-o/symbols-4.s`
Exercises Mach-O reference attributes and dead-strip control: `.reference`, `.lazy_reference`, `.private_extern`, and `.no_dead_strip` are applied to undefined, defined, global, and private symbols. It is about symbol metadata transitions, not code generation. Study note: the permutations make it useful for understanding which attributes require prior definition versus only prior declaration.
