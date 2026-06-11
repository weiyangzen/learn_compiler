# Research: sources/binutils-gdb/gas/testsuite/gas/i386/sse2avx.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse2avx.s`
Primary SSE-to-AVX promotion corpus in both syntaxes, with explicit non-converted `data16 ldmxcsr/stmxcsr` exceptions and huge coverage from AES to comparisons to integer vector ops; role is conversion heuristic regression testing; risk is instruction-specific exceptions and operand-order mismatches between syntaxes.
