# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-swap.s

Source group: `group-000240-2ffc1fabe4b5`
Grouped report: `Docs/researches/groups/group-000240-2ffc1fabe4b5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-swap.s`
- Purpose: smaller source-swapping/encoding-options companion focused on move instructions (`mov*`, `vmov*`) for XMM/YMM and both AT&T/Intel syntaxes.
- Dependencies/integration: useful for checking operand-order normalization on move-family instructions, especially scalar three-operand `vmovsd/vmovss`; study note is that it isolates simpler cases from the huge `-swap-2` matrix.
