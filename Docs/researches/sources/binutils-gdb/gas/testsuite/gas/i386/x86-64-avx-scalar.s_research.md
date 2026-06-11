# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-scalar.s

Source group: `group-000240-2ffc1fabe4b5`
Grouped report: `Docs/researches/groups/group-000240-2ffc1fabe4b5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-scalar.s`
- Purpose: comprehensive scalar AVX corpus for `sd`/`ss` arithmetic, comparisons, conversions, moves, immediate-compare forms, rich addressing, and both AT&T/Intel syntaxes under `.allow_index_reg`.
- Dependencies/integration: depends on scalar AVX operand ordering, comparison mnemonic aliases, size inference, and syntax frontend parity; risk is sheer volume, but it serves as a core regression source for scalar encoding rules.
