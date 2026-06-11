# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-simple-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-simple-2.s`
Purpose: simple SCFI testcase using numeric DWARF register numbers in CFI directives. Symbols/config: `foo`; push/pop `%rbp`, `.cfi_offset 6,-16`, `.cfi_restore 6`. Dependencies/integration: numeric-register CFI parsing with SCFI. Risks/study: compact compatibility check.
