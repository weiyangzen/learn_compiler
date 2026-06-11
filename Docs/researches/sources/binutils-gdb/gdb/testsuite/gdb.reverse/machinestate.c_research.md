# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/machinestate.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/machinestate.c`
State-restoration test across storage classes: register, auto, function-static, module-static, and global variables, with `hide(int)` calls to defeat optimization. Each helper increments a variable at a marked line, so reverse execution can verify machine state beyond just registers.
