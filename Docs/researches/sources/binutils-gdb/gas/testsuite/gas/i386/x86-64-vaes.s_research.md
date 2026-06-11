# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-vaes.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-vaes.s`
Checks 64-bit VAES instruction support (`vaesenc`, `vaesenclast`, `vaesdec`, `vaesdeclast`) on YMM-register and memory forms in AT&T and Intel syntax. `_start` anchors the test; the important configuration is that Intel syntax accepts both explicit `YMMWORD PTR` and bare `[rcx]` memory spellings. Risk is mostly operand-order regressions between syntax modes.
