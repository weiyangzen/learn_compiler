# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/c-fld-fsd-fail.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/c-fld-fsd-fail.s`
Purpose: negative test for compressed floating load/store eligibility. Symbols/config: `fld fa0, 0(a0)`, `fsd fa0, 0(a0)`. Integration role: ensures these forms do not compress illegally, or are rejected in a mode lacking required support. Risks/study: depends on target mode outside the file.
