# Research: sources/binutils-gdb/gas/testsuite/gas/cris/brokw-3b.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/brokw-3b.s`
Purpose: CRISv32 variant of the previous switch-table/broken-word test, using `lapc`, `acr`, and `jump acr` instead of PC-relative `adds.w`. The `.word symN - .` pattern makes offsets self-relative at each entry. Integration role: validates v32-specific switch lowering and secondary-branch generation.
