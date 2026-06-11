# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-evex-lig-2.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-evex-lig-2.s`
Purpose: tests `{evex}`-forced encodings for non-LIG scalar and insert/extract instructions under a mode described as `-mevexlig=256`. Important items are explicit `{evex}` prefixes, `{store}` on `vpextrw`, scalar `vmovd/vmovq`, extract/insert families, and mixed register/memory forms. Integration role is verifying that GAS can force EVEX encodings for instructions that are not inherently length-agnostic and that operand forms remain valid; risk/study note: this is a nuanced encoding-selection test rather than an ISA-feature test.
