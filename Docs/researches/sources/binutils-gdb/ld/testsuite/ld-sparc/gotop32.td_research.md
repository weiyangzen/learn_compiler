# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/gotop32.td

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/gotop32.td`
Harness expectation for `gotop32.s`. It links as shared PIC and verifies the `.data` section contents remain `12345678 deadbeef`. Integration role is confirming relocation processing does not corrupt original data layout. Study note: the test checks static data placement, not execution.
