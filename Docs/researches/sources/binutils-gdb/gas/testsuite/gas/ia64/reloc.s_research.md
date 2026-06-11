# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/reloc.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/reloc.s`
Purpose: positive IA-64 relocation coverage across code and data. Dependencies/integration: exercises plain symbol, GP-relative, LTOFF, PLTOFF, function-pointer, PC-relative, segment/section relative, LTV/TLS relocations, `@ltoffx` plus `ld8.mov`, and branch/check relocation consumers. Risks/study notes: because many relocations only differ by operand context, this file is most useful paired with objdump/readelf expectations elsewhere; visible source primarily asserts assembly acceptance and relocation selection.
