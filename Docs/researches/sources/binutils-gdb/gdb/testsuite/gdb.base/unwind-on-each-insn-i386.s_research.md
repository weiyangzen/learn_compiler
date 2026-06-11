# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/unwind-on-each-insn-i386.s

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unwind-on-each-insn-i386.s`
Handwritten/generated 32-bit i386 fixture for unwinder testing: it defines `foo` and `bar` plus full DWARF sections, line tables, and CFI. Important details are the frame setup/teardown instructions and the intentionally commented-out CFA reset directives after `popl %ebp`/`leave`, which makes this useful for per-instruction unwind edge cases. It integrates as the non-C companion to `unwind-on-each-insn.c`; main risk is that the test depends on exact ABI, CFI, and compiler-version-shaped debug metadata.
