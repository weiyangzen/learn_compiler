# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/symbol_needs_eval.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/symbol_needs_eval.c`
Minimal labeled `main` plus global `exec_mask = 1`, used where a symbol’s value must be computed by evaluating DWARF rather than read as a plain constant. The global is the likely target object for such evaluation; the source itself stays intentionally simple.
