# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-ifma.s

Source group: `group-000240-2ffc1fabe4b5`
Grouped report: `Docs/researches/groups/group-000240-2ffc1fabe4b5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-ifma.s`
- Purpose: positive AVX-IFMA coverage using macro `test_insn` for `vpmadd52huq`/`vpmadd52luq`, spanning default, `{evex}`, `{vex}`, memory, high registers, and then explicit `.arch .avx_ifma`.
- Dependencies/integration: macro structure keeps the two mnemonics aligned and highlights encoding-selection behavior; risk is mostly absence of invalid permutations and mask/broadcast coverage.
