# Research: sources/binutils-gdb/gas/testsuite/gas/macros/and.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/and.s`
Regression for `.if` expression parsing with bitwise `&` inside a macro. `TFLAG_C == 1` defines a symbol-like equality expression, then macro `check` evaluates `(0 & TFLAG_C)`. Integration role is expression evaluator correctness inside macro conditionals.
