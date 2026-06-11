# Research: sources/binutils-gdb/gold/testsuite/pie_copyrelocs_shared_test.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/pie_copyrelocs_shared_test.cc`
Purpose: shared-object side of a PIE copy-reloc test. It only defines global `glob_a = 128`; integration is to export data that a PIE executable compiled without `-fpie` may access via copy relocations. Study note: all semantics are in relocation model, not code.
