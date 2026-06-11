# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-xsaves.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-xsaves.s`
Parallel to `xsavec`, but for supervisor-state forms `xsaves64` and `xrstors64`, each in AT&T and Intel syntax with two memory shapes. The file’s role is to validate assembler support for these XSAVE extensions, not runtime semantics or feature checks. Risk is again alias/width handling.
