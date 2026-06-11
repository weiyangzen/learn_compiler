# Research: sources/binutils-gdb/gas/testsuite/gas/crx/gas-segfault.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/crx/gas-segfault.s`
Purpose: regression for PR 1063 where a very long mangled symbol name used to crash GAS. The file defines a huge function name, calls it from `_main`, and uses normal ELF metadata. Study note: crash-proofing/strtab handling is the point, not opcode variety.
