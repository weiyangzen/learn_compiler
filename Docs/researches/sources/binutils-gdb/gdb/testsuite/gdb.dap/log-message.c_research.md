# Research: sources/binutils-gdb/gdb/testsuite/gdb.dap/log-message.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dap/log-message.c`
Purpose: evaluates log-message formatting around expressions. Global `global_variable` and function `func(int local)` make both global and local names available at `HERE`; `main` initializes the global then calls `func`. Study note: the subtraction expression gives a nontrivial but simple evaluation payload.
