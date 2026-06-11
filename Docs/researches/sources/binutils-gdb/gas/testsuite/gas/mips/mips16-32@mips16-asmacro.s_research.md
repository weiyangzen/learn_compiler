# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-32@mips16-asmacro.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-32@mips16-asmacro.s`
Purpose: wrapper file that forces `.set mips32` and then includes `mips16-asmacro.s`. Dependency is explicit on the included source; integration role is verifying `asmacro` behavior when MIPS16 assembly macros are interpreted in a MIPS32-capable environment.
