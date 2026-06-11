# Research: sources/binutils-gdb/ld/testsuite/ld-sh/vxworks1-lib.td

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/vxworks1-lib.td`
Expectation file for the previous SH VxWorks library test. It matches a `TEXTREL` dynamic tag entry and passes if present. Integration role is harness-side verification of linker output, not code generation. Study note: the regex makes clear the intended outcome is a text relocation, not its avoidance.
