# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-dup-frame.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-dup-frame.S`
This x86_64 assembly is mostly compiler-generated, but the `.debug_frame` FDE for `stop_frame` is hand-edited to emit many `DW_CFA_same_value` rules for registers 0..16. Important code symbols are `stop_frame`, `first_frame`, and `main`; important metadata is the contrast between modified `.debug_frame` and untouched `.eh_frame`, plus location lists in `.debug_loc`. It integrates as a call-frame-info regression checking duplicate/same-value register handling. Risk/study point is divergence between unwind sources: debugger behavior may differ depending on whether it reads `.debug_frame` or `.eh_frame`.
