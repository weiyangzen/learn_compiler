# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-suffix-bad.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-suffix-bad.s`
Negative test for suffix/type mismatches in 64-bit mode: intentionally illegal `or{b,w,l,q}` operand combinations and invalid `pushq/popq/callq/jmpq` uses on `%ax`. `start` is only a label; the file’s role is diagnostic coverage for suffix validation logic in GAS’s x86 front end. Study note: this is a good map of where suffix selection is operand-driven rather than freely overridable.
