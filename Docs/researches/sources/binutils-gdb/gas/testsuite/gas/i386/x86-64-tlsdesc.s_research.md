# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-tlsdesc.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-tlsdesc.s`
Focused TLSDESC relocation test using `leaq/lea` in AT&T and Intel syntax, again including extended destination registers like `%r16` and `%r20`. `_start` is just a relocation emission anchor; this file integrates with x86-64 ELF relocation generation and syntax-specific pretty-printing of `foo@TLSDESC`. Risk is small but ABI-relevant because TLSDESC relocations must be emitted exactly.
