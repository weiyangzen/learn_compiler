# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-condbreak-fail.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-condbreak-fail.c`
Negative-path breakpoint-condition target where `cond_fail()` dereferences null and `foo()` increments `global_counter`. It lets MI verify behavior when breakpoint condition evaluation crashes inside the inferior; the risk is intentional process faulting.
