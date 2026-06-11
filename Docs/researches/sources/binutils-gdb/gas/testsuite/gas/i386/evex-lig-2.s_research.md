# Research: sources/binutils-gdb/gas/testsuite/gas/i386/evex-lig-2.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/evex-lig-2.s`
Purpose: tests forced EVEX encoding of non-LIG instructions under a harness configured with `-mevexlig=256`. It covers scalar move/extract/insert and pin/pextr instructions with register and memory operands, plus `{store}` on `vpextrw`. Integration role is EVEX prefix policy and L-bit handling; risk is emitting wrong vector length or rejecting valid forced-EVEX scalar encodings.
