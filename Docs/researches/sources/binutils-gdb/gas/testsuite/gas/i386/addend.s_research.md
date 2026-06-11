# Research: sources/binutils-gdb/gas/testsuite/gas/i386/addend.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/addend.s`
Tiny GOT-relocation addend test in both AT&T and Intel syntax: `foo@GOT` and `foo@GOT + 4`. The important symbol is unresolved `foo`; this checks parser/reloc handling of addends attached to GOT references, which is easy to regress when syntax frontends differ.
