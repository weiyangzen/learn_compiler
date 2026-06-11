# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ref-missing-frame-main.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ref-missing-frame-main.c`
- Purpose: main program for the missing-frame-base testcase.
- Important symbols/configuration: local `main_var = 1`; calls `func_nofb()` and `func_loopfb()`.
- Dependencies/integration: pairs with `dw2-ref-missing-frame-func.c` and synthetic DWARF in `dw2-ref-missing-frame.S`.
- Risks/study notes: useful as a control frame with normal compiled debug info above the problematic frames.
