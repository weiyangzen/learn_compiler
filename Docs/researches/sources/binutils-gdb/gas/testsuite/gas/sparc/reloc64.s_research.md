# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/reloc64.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/reloc64.s`
Purpose: extensive sparc64 relocation-expression coverage. Important symbols/config: `%uhi/%ulo`, `%hh/%hm/%lm/%lo`, `%h44/%m44/%l44`, `%hix/%lox`, `%h34/%l34` applied to constants, symbols, and symbol+constant expressions. Dependencies/integration: core relocation expression parser and emission for 64-bit address materialization sequences. Risks/study notes: this is a high-value ABI test because it mixes many relocation families and addended-symbol forms.
