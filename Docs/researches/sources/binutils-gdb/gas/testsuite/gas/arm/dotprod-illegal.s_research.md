# Research: sources/binutils-gdb/gas/testsuite/gas/arm/dotprod-illegal.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/dotprod-illegal.s`
Purpose: negative dot-product instruction validation. Important symbols/config: wrong suffixes (`.s8/.u16/.u32`), bad scalar base regs, bad lane indices for `vudot/vsdot`. Dependencies: dot-product extension parser/type checker. Integration role: rejects malformed dot-product forms. Risks/study: tightly scoped.
