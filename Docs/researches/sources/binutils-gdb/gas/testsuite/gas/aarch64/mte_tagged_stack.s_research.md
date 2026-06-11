# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/mte_tagged_stack.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mte_tagged_stack.s`
CFI-focused test for `.cfi_mte_tagged_frame` in a normal prologue/epilogue context. It integrates DWARF CFI emission with AArch64 MTE-specific frame metadata; risk is mostly assembler/debug-info coupling.
