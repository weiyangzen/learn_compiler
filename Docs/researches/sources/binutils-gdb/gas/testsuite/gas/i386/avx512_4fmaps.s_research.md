# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512_4fmaps.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_4fmaps.s`
Purpose: positive AVX512_4FMAPS coverage. Important config/symbols: tests mask and zero decorators, large/disp8-friendly displacements, AT&T and Intel syntax, and the unusual XMM-sized memory source in Intel syntax despite ZMM/XMM register-group semantics. Dependencies/integration: validates special operand-format handling for 4FMAPS. Risks/study notes: good file for disp8 compression and grouped-register semantics.
