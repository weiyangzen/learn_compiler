# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/reloc-bad.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/reloc-bad.s`
Purpose: negative relocation test for IA-64 relocation operators used in unsupported contexts. Dependencies/integration: probes GAS validation around `@gprel`, `@ltoff`, `@pltoff`, `@fptr`, `@pcrel`, `@segrel`, `@secrel`, `@ltv`, `@iplt`, `@tprel`, `@dtpmod`, and nested `@ltoff(...)` forms across instructions and `.xdata*`. Risks/study notes: strongest value is context sensitivity, e.g. operators that are valid in data but not `adds`, or vice versa.
