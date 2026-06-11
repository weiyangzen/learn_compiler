# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-align-branch-1.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-align-branch-1.s`
Layout-heavy branch-alignment case with many conditional and unconditional branches around filler instructions and local labels `.L_2/.L_3`; role is testing alignment heuristics for taken branches and jump sequences; risk is highly size-sensitive behavior.
