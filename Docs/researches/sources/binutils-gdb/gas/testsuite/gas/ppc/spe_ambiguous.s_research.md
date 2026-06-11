# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/spe_ambiguous.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/spe_ambiguous.s`
Purpose: targeted ambiguity/alias resolution test for SPE mnemonics. Symbols/config: pairs like `evsubfw` vs `evsubw`, `evnor` vs `evnot`. Integration role: checks gas chooses the correct encoding for spellings that could otherwise alias. Risks/study: good small file for understanding overlapping mnemonic families.
