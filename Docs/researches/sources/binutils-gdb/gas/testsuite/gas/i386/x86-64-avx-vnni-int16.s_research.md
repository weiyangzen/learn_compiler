# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-vnni-int16.s

Source group: `group-000240-2ffc1fabe4b5`
Grouped report: `Docs/researches/groups/group-000240-2ffc1fabe4b5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-vnni-int16.s`
- Purpose: positive AVX-VNNI-INT16 coverage for `vpdpwsud[s]`, `vpdpwusd[s]`, and `vpdpwuud[s]`, with XMM/YMM, memory forms, displacement boundaries, and Intel syntax mirrors.
- Dependencies/integration: exercises vector-width selection, signed/unsigned mnemonic families, and memory encoding limits; risk is no explicit encoding override tests here.
