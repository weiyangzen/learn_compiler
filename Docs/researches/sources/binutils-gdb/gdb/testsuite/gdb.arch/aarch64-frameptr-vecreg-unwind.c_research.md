# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-frameptr-vecreg-unwind.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-frameptr-vecreg-unwind.c`
Purpose: tests unwinding when frame pointer `x29` is temporarily described as living in vector register `d0`. Important symbols: `test_function`, inline asm using `fmov`, `.cfi_register x29, d0`, `.cfi_restore x29`, and breakpoint call to `dummy`; dependency is AArch64 asm plus DWARF CFI directives understood by the assembler/debugger. Integration/risk/study: this targets unusual unwind metadata paths; risk is assembler/debug-info toolchain sensitivity and dependence on exact CFI emission.
