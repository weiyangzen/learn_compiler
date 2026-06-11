# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-3-invalid.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-3-invalid.s`
Negative coverage for `bfmlslb`, testing bad operand classes, illegal source register numbers for indexed form, index range errors, wrong destination width, and invalid `movprfx` interactions. The dependency is on the same tied-destination and fusion rules used by other destructive SVE/SME operations.
