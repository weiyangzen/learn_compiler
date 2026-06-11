# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-no-code-cu.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-no-code-cu.c`
This file only defines global `var` and no functions. It integrates as a no-code compilation-unit case, likely to ensure GDB handles data-only CUs correctly. Important symbol is just `var`. Study note: absence of text is the whole edge case.
