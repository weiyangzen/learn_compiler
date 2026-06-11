# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watch-bitfields.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watch-bitfields.c`
Bitfield-heavy global `struct foo q` with signed/unsigned fields of varied widths, then many increments/decrements in `main`. It exists to probe watchpoint handling and value decoding on packed bitfield writes, especially signed underflow like `q.g = -7` and `q.h = -8`. Risk is ABI/layout dependence across targets and compilers.
