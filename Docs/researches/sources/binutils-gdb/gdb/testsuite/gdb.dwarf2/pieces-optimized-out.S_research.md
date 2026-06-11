# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/pieces-optimized-out.S

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/pieces-optimized-out.S`
Frozen i386 optimized assembly plus DWARF for `pieces-optimized-out.c`, modeling a struct with full fields and bitfields where parts become optimized out. Key debug artifacts are the composite loclists `LLST0`/`LLST1`, variable `s`, and `v`’s changing locations via `DW_OP_piece`/stack-value expressions; the code and CFI are minimal support. Integration role is checking GDB’s handling of partially unavailable pieces under optimization; risk is that compiler-shaped assembly/debug coupling is intentionally preserved and should not be regenerated casually.
