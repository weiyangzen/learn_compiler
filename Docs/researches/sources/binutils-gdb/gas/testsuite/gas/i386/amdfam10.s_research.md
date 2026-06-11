# Research: sources/binutils-gdb/gas/testsuite/gas/i386/amdfam10.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/amdfam10.s`
Tests AMD Family 10-era instructions in both syntaxes: `lzcnt`, `popcnt`, `extrq`, `insertq`, `movntsd`, and `movntss`, ending with `.p2align 4,0`. Integration role is feature gating plus Intel/AT&T parity; the immediate forms of `extrq/insertq` are the main syntax hotspot.
