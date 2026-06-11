# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-addend-0.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-addend-0.s`
Purpose: relocatable MIPS16 branch-with-addend test where `foo` appears before local target `bar`. Important role is relocation generation rather than absolute folding; risk is branch addend encoding against a later local label.
