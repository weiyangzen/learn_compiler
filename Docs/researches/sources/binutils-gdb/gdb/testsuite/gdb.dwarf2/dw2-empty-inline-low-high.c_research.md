# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-empty-inline-low-high.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-empty-inline-low-high.c`
This source provides a simple `main` with labeled instruction points `main_label` through `main_3` and side effects on `global_var`. It exists so a companion-generated DWARF test can attach an inline instance with an empty low/high PC range to concrete addresses in a normal function. Integration role is as code-address scaffolding. Risk/study note: the labels and comment markers (`main decl line`, `foo call line`) are the important API, not the arithmetic.
