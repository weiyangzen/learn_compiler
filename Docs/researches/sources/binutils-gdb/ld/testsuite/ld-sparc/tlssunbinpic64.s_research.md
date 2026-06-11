# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbinpic64.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbinpic64.s`
64-bit SPARC counterpart to `tlssunbinpic32.s`. It retains the same GD/LD/IE/LE coverage and aligned `.tdata`, but uses `ldx` and 64-bit calling/addressing conventions. Integration and risks are unchanged apart from pointer width. Study note: compare paired instructions to see exactly where 64-bit relocation forms differ.
