# Research: sources/binutils-gdb/gas/testsuite/gas/cris/rd-pcrel1.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-pcrel1.s`
Purpose: PC-relative expression evaluation test using `.` and label arithmetic in both immediate and memory forms. Labels `x/xx/y/yy/z` and inner labels `y00` etc. create forward/backward/self-relative variants. Risk/study: good study file for how GAS normalizes `.+N` and `label-(other-const)` on CRIS.
