# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-fixed-point.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-fixed-point.c`
This source defines several integer-backed globals whose comments explain they simulate Ada fixed-point variables with different deltas/ranges. Important symbols are `pck__fp1_var`, `pck__fp1_var2`, `pck__fp2_var`, `pck__fp3_var`, and `pck__fp1_range_var`; `<stdint.h>` provides fixed-width storage types. Integration role is to give GDB concrete storage values while some other debug description likely interprets them as fixed-point. Study note: without the companion DWARF, only the raw storage encodings and Ada-intent comments are visible.
