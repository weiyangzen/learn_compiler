# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/natural-32.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/natural-32.s`
Purpose: tests “natural” register/instruction aliases in a 32-bit context. Important symbols/config: `%ncc`, `ldn/ldna/stn/stna`, `slln/srln/sran`, `casn/casna`, `clrn`. Dependencies/integration: assembler alias expansion for natural-width operations. Risks/study notes: paired with `natural.s`; differences likely come from test harness/target expectations elsewhere.
