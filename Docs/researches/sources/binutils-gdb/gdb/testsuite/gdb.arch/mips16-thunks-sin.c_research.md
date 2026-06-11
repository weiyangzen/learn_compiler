# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/mips16-thunks-sin.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/mips16-thunks-sin.c`
Purpose: part of a larger MIPS16 thunk/call-chain scenario using libm. `sinhelper` and `lsinhelper` increment shared global `i`, call `sin`, then call mixed regular/MIPS16 helper functions, including `sinfrob16`, `sinfrob`, `sinmips16`, `sinblah`, `sinblah16`, and `lsinmips16`. Integration role is exercising direct calls across multiple files and calling conventions; risk is dependence on libm and exact thunk generation.
