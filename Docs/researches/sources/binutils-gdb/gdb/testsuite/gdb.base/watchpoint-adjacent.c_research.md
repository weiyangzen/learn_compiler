# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-adjacent.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-adjacent.c`
Parameterized adjacent-field watchpoint test using macro `VAR_TYPE`, an `aligned(8)` wrapper, and `assert`s that force `a` and `b` to share the same 8-byte watch region. `writer` only writes fields, `reader` only reads them, and `main` breaks after `reader()` for read-watch testing. Dependencies include `stdint.h`, `assert.h`, and a harness-provided `VAR_TYPE`; risk is layout sensitivity if the macro type changes assumptions.
