# Research: sources/binutils-gdb/gdb/testsuite/gdb.tui/tailcall-debug.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/tailcall-debug.c`
Purpose: crafted source for tailcall/TUI debugging with manually adjusted DWARF. Important symbols: `global_var`, labels `callee_label`, `caller_label`, `main_label`, `callee`, `caller`. Dependencies/role: comments explain that external DWARF generation splits `caller` into two logical functions, so the source shape is intentionally matched to debug-info surgery. Risks/study notes: source alone does not show the split; the study point is the labeled call boundary.
