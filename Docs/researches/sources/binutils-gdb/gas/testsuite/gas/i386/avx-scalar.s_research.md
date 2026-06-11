# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx-scalar.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-scalar.s`
Very broad scalar AVX coverage for single- and double-precision VEX forms, compare pseudo-mnemonics, conversions, memory addressing variants, and both AT&T/Intel syntaxes. Important symbols are mostly the instruction families themselves; integration-wise this is a parser/encoder torture test for scalar AVX aliases and operand-order rules. Main risks are alias normalization, memory operand printing/parsing symmetry, and accidental divergence between syntax frontends.
