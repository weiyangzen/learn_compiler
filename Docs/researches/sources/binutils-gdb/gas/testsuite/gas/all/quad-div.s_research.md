# Research: sources/binutils-gdb/gas/testsuite/gas/all/quad-div.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/all/quad-div.s`
64-bit constant-folding overflow test for `.quad` division/modulo with `INT_MIN/LONG_MIN / -1`, using `.rept` to turn wrong results into observable errors. It is a clever arithmetic regression for host-width-dependent assemblers.
