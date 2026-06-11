# Research: sources/binutils-gdb/ld/testsuite/ld-powerpc/symtocbase-1.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/symtocbase-1.s`
Creates large `.toc`, descriptor-like symbol `x`, data symbol `i`, stores `.TOC.@tocbase`, `.x@tocbase`, `.y@tocbase`, and code `.x` loading `i` from TOC. Purpose is `@tocbase` value consistency across large TOCs/objects.
