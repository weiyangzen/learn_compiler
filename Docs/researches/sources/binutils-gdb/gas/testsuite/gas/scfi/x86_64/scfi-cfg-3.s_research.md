# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfg-3.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfg-3.s`
Purpose: CFG testcase with direct `jmp` to other functions and to a label defined in another function. Symbols/config: functions `foo_handler` and `bar`; local labels `.L2/.L3/.L5`. Dependencies/integration: CFG should not spuriously warn about unresolved external jump targets. Risks/study: odd but realistic tail-call/control-transfer patterns.
