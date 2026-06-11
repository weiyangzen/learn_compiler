# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ref-missing-frame-func.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ref-missing-frame-func.c`
- Purpose: provides concrete function bodies and anchor labels for tests involving missing or self-referential frame-base expressions.
- Important symbols/configuration: `func_nofb` and `func_loopfb`; labels `func_nofb_label` and `func_loopfb_label`; local variables are commented out so only debug-side synthetic vars matter.
- Dependencies/integration: companion `dw2-ref-missing-frame.S` creates variables referring to `DW_OP_fbreg`.
- Risks/study notes: runtime code is empty; test value is entirely in how GDB resolves frame-base references.
