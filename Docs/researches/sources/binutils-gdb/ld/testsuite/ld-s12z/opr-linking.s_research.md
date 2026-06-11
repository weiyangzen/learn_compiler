# Research: sources/binutils-gdb/ld/testsuite/ld-s12z/opr-linking.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s12z/opr-linking.s`
Purpose: S12Z operand-linking test combining real instructions with symbolic operands `bar`, `wiz`, and `foo`. Important instructions are `divs.lw d7, bar, wiz` and `clr.b foo`, which should generate linker-resolved operand relocations. Integration role: checks S12Z-specific operand relocation handling, not runtime behavior. Risk: architecture-specific encoding knowledge sits outside this file.
