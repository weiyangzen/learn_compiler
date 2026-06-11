# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-empty-pc-range.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-empty-pc-range.S`
This assembly defines two subprogram DIEs over the same text region: `realrange` spans `pc_start..pc_end`, while `emptyrange` has `low_pc == high_pc`. It integrates as a regression for zero-length PC range handling in subprogram discovery and breakpoint logic. Important symbols are just the CU, the two subprogram names, and the shared address anchors. Risk is the intentionally degenerate second range, which should be treated as empty rather than executable.
