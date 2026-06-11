# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-skip-prologue.S

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-skip-prologue.S`
- Purpose: synthetic DWARF/line-table testcase for skip-prologue logic with inlined subroutines, optional lexical blocks, and a fabricated location list.
- Important symbols/configuration: pointer-size macro `PTRBITS`; CU producer string intentionally set to `GNU C 4.5.0`; two subprogram DIEs both named `func`, one for `func_*` and one for `fund_*`; child DIEs for `inlined`, `inlined2`, optional `otherinline`, optional lexical block; location list `loclist` exists only to make GDB think the CU has loclists.
- Dependencies/integration: depends on labels from `dw2-skip-prologue.c`; line table alternates between `main.c` and `other.c` to shape SAL/prologue decisions.
- Risks/study notes: heavily test-harness-specific and macro-controlled (`INLINED`, `LEXICAL`, `PTRBITS`); comments show several constructs exist solely to steer internal GDB heuristics.
