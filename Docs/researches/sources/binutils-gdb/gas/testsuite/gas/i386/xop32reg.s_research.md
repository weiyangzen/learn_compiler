# Research: sources/binutils-gdb/gas/testsuite/gas/i386/xop32reg.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/xop32reg.s`
Raw-encoding test that emits literal `.long/.word/.byte` sequences, likely for XOP register decoding corner cases in 32-bit mode. There are no symbolic mnemonics, only `_start`; integration is with disassembly/decoder expectations rather than assembler parsing. Risk is opacity: without decoding externally, intent is harder to maintain.
