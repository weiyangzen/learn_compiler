# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-vpclmulqdq.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-vpclmulqdq.s`
Tests 64-bit `vpclmulqdq` and its mnemonic aliases (`vpclmulhqhqdq`, etc.) on YMM operands, with immediates and memory addressing in AT&T and Intel syntax. `_start` is the only symbol; the important behavior is three-operand AVX ordering plus alias mapping from specialized names back to immediate-selector encodings. Risk is mostly alias/operand-order drift.
