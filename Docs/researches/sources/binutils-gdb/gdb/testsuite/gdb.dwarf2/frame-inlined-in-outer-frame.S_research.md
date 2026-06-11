# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/frame-inlined-in-outer-frame.S

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/frame-inlined-in-outer-frame.S`
Cross-architecture assembly program that mimics fully inlined `bar` inside `foo` inside `_start`, with architecture-specific `RETURN_ADDRESS_REGNO` and `exit_0` syscall sequences. Key exported anchors are `__cu_low_pc`, `__start_low_pc`, `__foo_low_pc`, `__bar_low_pc`, and matching high PCs, plus the `.cfi_undefined` RA state. It integrates as a frame-unwinding/inlined-frame debugger test; risk is platform sensitivity, especially around CFI register numbers and PowerPC64 ELFv1/v2 entry conventions.
