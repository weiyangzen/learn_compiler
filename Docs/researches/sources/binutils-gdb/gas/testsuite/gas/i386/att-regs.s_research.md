# Research: sources/binutils-gdb/gas/testsuite/gas/i386/att-regs.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/att-regs.s`
Parser stress test for `.att_syntax noprefix`, arch changes, and register-name lexing across 16/32/64-bit modes, including `st`, control/debug/test regs, MMX/XMM/YMM, and a label named `ymm8:`. Its integration role is ensuring tokens are interpreted correctly as registers or symbols depending on context; the main risk is ambiguity in noprefix AT&T syntax.
