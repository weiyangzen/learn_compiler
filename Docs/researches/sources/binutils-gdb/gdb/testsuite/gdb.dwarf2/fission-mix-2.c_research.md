# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-mix-2.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-mix-2.c`
Support TU for mixed fission/type-unit testing: it includes `fission-mix.h`, defines global `struct s bar`, and exports `func2` that writes `bar.x`. Its only visible dependency is the shared header type `struct s`; the study point is that having the same type across multiple CUs encourages DWARF type-unit emission and cross-CU reuse.
