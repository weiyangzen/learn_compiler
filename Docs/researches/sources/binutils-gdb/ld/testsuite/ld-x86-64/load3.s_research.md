# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/load3.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/load3.s`
Purpose: uses `movrs` pseudo/instruction form with GOTPCREL references, including invalid-looking registers like `%r21d/%r21`, plus hidden `bar`. Integration role is assembler/linker coverage for extended encodings and relaxation guards. Risk/study note: unusual registers/`movrs` forms indicate this is likely targeting special assembler support and error paths.
