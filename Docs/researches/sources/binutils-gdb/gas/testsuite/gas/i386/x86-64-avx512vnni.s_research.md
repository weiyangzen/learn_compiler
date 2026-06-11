# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512vnni.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512vnni.s`
Purpose: validates zmm `AVX512VNNI` dot-product instructions `vpdpwssd`, `vpdpwssds`, `vpdpbusd`, and `vpdpbusds`. Important coverage includes writemasks, zeroing, regular memory operands, and broadcast tuple cases like `{1to16}`. Integration role is EVEX encoding-table validation for mixed signed/unsigned dot-product forms; risk/study note: the file is strong on tuple/broadcast boundaries, but it does not test smaller VL widths.
