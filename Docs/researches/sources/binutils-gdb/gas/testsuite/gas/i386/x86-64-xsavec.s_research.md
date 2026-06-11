# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-xsavec.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-xsavec.s`
Small 64-bit XSAVEC test covering `xsavec64` with simple and indexed memory operands in both syntax modes. `_start` is only scaffolding; integration is opcode recognition for the compacted XSAVE form and correct 64-bit memory parsing. Risk is narrow and mostly about mnemonic/width spelling.
