# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-stack-boundary.S

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-stack-boundary.S`
- Purpose: hostile DWARF expression testcase for DWARF evaluation stack underflow/overflow boundaries.
- Important symbols/configuration: variable `underflow` has location expression containing only `DW_OP_plus`; variable `overflow` has 100 repeated `DW_OP_lit2` followed by `DW_OP_stack_value`; both live in a minimal CU.
- Dependencies/integration: no executable code required; this targets GDB’s DWARF expression evaluator.
- Risks/study notes: expressions are intentionally malformed or extreme; expected behavior is safe error reporting rather than crashes or unbounded stack growth.
