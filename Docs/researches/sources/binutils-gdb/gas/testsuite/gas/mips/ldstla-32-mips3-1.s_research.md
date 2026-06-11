# Research: sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-32-mips3-1.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-32-mips3-1.s`
Purpose matches `ldstla-32-1.s` but under `.set mips3`, so the same large constants are checked when MIPS III features are explicitly enabled. Study note: this isolates ISA-level acceptance from generic 32-bit macro behavior; risk is mode-dependent expansion drift between default and `mips3`.
