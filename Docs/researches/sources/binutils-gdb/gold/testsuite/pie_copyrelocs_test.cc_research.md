# Research: sources/binutils-gdb/gold/testsuite/pie_copyrelocs_test.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/pie_copyrelocs_test.cc`
Purpose: executable side of the copy-reloc test. It imports `glob_a` and returns `glob_a - 128`; integration is a minimal runtime assertion that data access from a PIE to shared data resolves correctly. Risk/study: comment notes the compile/link flag mismatch is the real stimulus.
