# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-evex-promote.s

Source group: `group-000240-2ffc1fabe4b5`
Grouped report: `Docs/researches/groups/group-000240-2ffc1fabe4b5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-evex-promote.s`
- Purpose: tests AVX10.2/256 EVEX promotion of VNNI-int8/VNNI-int16 and `vmpsadbw`, comparing ordinary forms with explicit `{evex}` forms under `.arch .avx10.2/256`, `.avx_vnni_int8`, and `.avx_vnni_int16`.
- Dependencies/integration: directly targets encoding-promotion behavior rather than simple mnemonic acceptance; risk is limited operand diversity, but the before/after `{evex}` pairing is the important signal.
