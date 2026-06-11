# Research: sources/binutils-gdb/gold/testsuite/aarch64_relocs.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/aarch64_relocs.s`
Dense AArch64 relocation corpus covering unsigned and signed absolute `MOVW` forms: `UABS_G0/G1/G2/G3`, `_NC` variants, and `SABS_G0/G1/G2`, all against the absolute symbols from `aarch64_globals.s`. It has no runtime purpose; study it as carefully chosen addend/range cases for linker relocation calculation and overflow policy.
