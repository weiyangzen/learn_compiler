# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/insns-bad-2.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/insns-bad-2.s`
Purpose: negative test for register availability by architecture, especially high registers like `a31/b31` and address-register use in `.arch c62x` versus later ISAs. It reuses the same `abs` patterns after multiple `.arch` changes and adds bad `ldb` uses at the end. Integration role is architecture-dependent operand validation; risk is incorrect feature gating when `.arch` changes mid-file.
