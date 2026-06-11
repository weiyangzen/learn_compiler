# Research: sources/binutils-gdb/gdb/testsuite/gdb.dap/stack-format.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dap/stack-format.c`
Purpose: call-stack formatting fixture with a simple chain `main -> z_3 -> z_2 -> z_1 -> function`. `function(int,char)` contains the `BREAK`, and each wrapper forwards arguments unchanged. Integration role is stack display and, paired with Python, frame elision behavior.
