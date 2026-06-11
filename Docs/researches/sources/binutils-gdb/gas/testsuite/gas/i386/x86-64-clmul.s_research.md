# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-clmul.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-clmul.s`
Purpose: tests PCLMULQDQ and alias mnemonics in 64-bit mode. Important symbols are `foo`, `pclmulqdq` with explicit immediate control, and the shorthand `pclmul{h/l}{hq/lq}dq` forms in both syntaxes. Integration role is verifying that GAS accepts both the generic immediate form and mnemonic aliases; risk/study note: this is a clean study file for alias-to-immediate relationships.
