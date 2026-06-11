# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-bad-mips-linkage-name.c

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-bad-mips-linkage-name.c`
Purpose: simple three-function C source used when DWARF linkage names are deliberately malformed on MIPS. `main`, `f`, and `g` each emit global labels.
Important symbols/configuration: `main_label`, `f_label`, `g_label`. Dependencies/integration: separate debug info likely injects problematic linkage names while code provides callable symbols. Risks/study notes: identical signatures for `f`/`g` help isolate naming errors from type differences.
