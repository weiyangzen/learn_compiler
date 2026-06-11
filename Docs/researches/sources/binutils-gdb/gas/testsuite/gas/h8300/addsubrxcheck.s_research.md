# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/addsubrxcheck.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/addsubrxcheck.s`
Purpose: small real function `_main` used as a regression around stack-pointer arithmetic and RX/addressing checks. Symbols/config: `.global _main`, prologue/epilogue with `r6/r7`, `.size`, `.end`. Dependencies/integration: exercises ordinary code generation patterns instead of isolated mnemonics. Risks/study: because it is real control flow, syntax or size regressions may show up differently than in one-line opcode tests.
