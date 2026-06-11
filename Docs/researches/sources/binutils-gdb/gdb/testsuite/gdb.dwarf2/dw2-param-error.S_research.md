# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-param-error.S

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-param-error.S`
- Purpose: synthetic DWARF for function `f` containing one bad parameter location and one valid one.
- Important symbols/configuration: data symbol `var = 23`; subprogram DIE for `f`; formal parameter `bad` has location `DW_OP_deref` with no address source, while `good` uses `DW_OP_addr var`; base type `int`.
- Dependencies/integration: depends on `f_start`/`f_end` exported by `dw2-param-error-main.c`; exercises GDB’s robustness when one parameter location expression is malformed.
- Risks/study notes: deliberately invalid DWARF should trigger graceful degradation, not crash or suppress unrelated valid parameter info.
