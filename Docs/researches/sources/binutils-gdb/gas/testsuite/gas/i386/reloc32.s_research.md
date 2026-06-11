# Research: sources/binutils-gdb/gas/testsuite/gas/i386/reloc32.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/reloc32.s`
Large relocation matrix for i386 using helper macros `bad` and `ill`, symbol `xtrn`, `_GLOBAL_OFFSET_TABLE_`, many TLS/GOT/PLT suffixes, and data directives down to `.byte`; role is comprehensive relocation taxonomy coverage for code and data expressions; dependencies are GAS relocation suffix parsing and conditional expected-failure gating; risk/study: `ill` marks known inconsistencies, so this file documents current behavior as much as intended behavior.
