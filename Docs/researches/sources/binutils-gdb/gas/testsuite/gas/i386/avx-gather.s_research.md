# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx-gather.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-gather.s`
Large gather-encoding matrix covering `vgather*` and `vpgather*` forms, both syntaxes, different vector widths, XMM/YMM index registers, scales, and carefully chosen displacement boundaries. Integration role is encoder correctness for complex addressing and register-class rules; risk is high because gather syntax is one of the most operand-sensitive AVX areas.
