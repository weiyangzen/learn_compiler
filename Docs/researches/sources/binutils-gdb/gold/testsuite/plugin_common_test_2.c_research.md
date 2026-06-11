# Research: sources/binutils-gdb/gold/testsuite/plugin_common_test_2.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_common_test_2.c`
Purpose: companion producer for common-symbol resolution. It defines `c1` with larger alignment, `c3`, `c4 = 40`, tentative `c5`, and `foo()` assigning values/validating `c5 == 50`; integration is to verify the plugin and linker pick correct definitions and alignment. Study note: alignment on `c1` feeds a later section-alignment check.
